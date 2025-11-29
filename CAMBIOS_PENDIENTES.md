# CAMBIOS PENDIENTES PARA EL TRAIDOR

## Estado Actual
El archivo App.jsx se restauró desde el backup pero está incompleto (termina en línea 482).
Necesita completarse con todas las pantallas faltantes y aplicar los siguientes cambios:

## CAMBIOS SOLICITADOS:

### 1. ✅ Pantalla de transición para Jugador 2
**Problema:** Cuando jugador1 termina de ver su equipo, pasa directamente a mostrar el equipo del jugador2 sin aviso.
**Solución:** Añadir `subPantallaPrep === 'transicion2'` entre 'jugador1' y 'jugador2'

**Código a añadir después de la pantalla jugador1:**
```javascript
if (subPantallaPrep === 'transicion2') {
  return (
    <div className="min-h-screen bg-gradient-to-br from-slate-900 via-slate-800 to-slate-900 p-8 flex items-center justify-center">
      <div className="bg-slate-800 rounded-xl shadow-2xl p-12 max-w-lg w-full border-2 border-blue-500 text-center">
        <h1 className="text-3xl font-bold text-white mb-6">PREPARACIÓN DE LA MISIÓN</h1>
        <p className="text-slate-300 mb-8 text-lg">
          Por favor, pasad el dispositivo al <span className="font-bold text-blue-400">{jugador2}</span> para que revise su equipo en secreto.
        </p>
        <button
          onClick={() => setSubPantallaPrep('jugador2')}
          className="bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 px-8 rounded-lg text-lg transition-colors"
        >
          SOY {jugador2.toUpperCase()}
        </button>
      </div>
    </div>
  );
}
```

**Cambiar en pantalla jugador1:** El botón debe ir a 'transicion2' en vez de 'jugador2':
```javascript
onClick={() => setSubPantallaPrep('transicion2')} // Cambiar de 'jugador2' a 'transicion2'
```

### 2. ❌ Botones en el header del juego (MI HISTORIAL y MIS INFILTRADOS)
**Ubicación:** A la izquierda del cronómetro en la pantalla de juego

**Código a reemplazar en la sección del header:**
```javascript
<div className="flex gap-4 items-center">
  {/* Botón MI HISTORIAL - Azul */}
  <button
    onClick={() => setMostrarHistorial(!mostrarHistorial)}
    className="bg-blue-600 hover:bg-blue-700 px-4 py-2 rounded-lg flex items-center gap-2"
  >
    <Eye size={20} className="text-white" />
    <span className="text-white font-bold">MI HISTORIAL</span>
  </button>
  
  {/* Botón MIS INFILTRADOS -Verde */}
  <button
    onClick={() => setMostrarInfiltrados(!mostrarInfiltrados)}
    className="bg-green-600 hover:bg-green-700 px-4 py-2 rounded-lg flex items-center gap-2"
  >
    <UserX size={20} className="text-white" />
    <span className="text-white font-bold">MIS INFILTRADOS</span>
  </button>
  
  {/* Cronómetro */}
  <div className="bg-slate-800 px-4 py-2 rounded-lg flex items-center gap-2">
    <Clock size={20} className="text-white" />
    <span className={`text-xl font-bold ${tiempoRestante <= 10 ? 'text-red-500' : 'text-white'}`}>
      {tiempoRestante}s
    </span>
  </div>
  
  {/* Botón pausa */}
  <button
    onClick={() => setMostrarMenuPausa(!mostrarMenuPausa)}
    className="bg-slate-700 hover:bg-slate-600 p-2 rounded-lg"
  >
    <Pause size={20} className="text-white" />
  </button>
</div>
```

### 3. ❌ Filtrar historial solo de misiones propias
**Problema:** El historial muestra todas las misiones, incluyendo las del rival
**Solución:** Filtrar por jugador actual

```javascript
{mostrarHistorial && (
  <div className="max-w-6xl mx-auto mb-4 bg-slate-800 p-4 rounded-lg">
    <h3 className="text-xl font-bold text-white mb-4">MI HISTORIAL DE MISIONES</h3>
    <div className="space-y-2 max-h-96 overflow-y-auto">
      {historialMisiones
        .filter(mision => mision.jugador === jugadorActual) // FILTRO AÑADIDO
        .map((mision, idx) => (
          <div key={idx} className="bg-slate-700 p-3 rounded">
            <p className="text-white font-bold">Ronda {mision.ronda}</p>
            <p className="text-slate-300 text-sm">Agentes: {mision.agentes.join(', ')}</p>
            <ul className="text-slate-400 text-xs mt-2 space-y-1">
              {mision.pistas.map((pista, pidx) => (
                <li key={pidx} className={pista.destacada ? 'text-yellow-400 font-bold' : ''}>
                  • {pista.texto} (informado por {pista.informante})
                </li>
              ))}
            </ul>
          </div>
        ))}
    </div>
  </div>
)}
```

### 4. ❌ Límites de encarcelamiento y eliminación
**A implementar:**
- Máximo 2 agentes encarcelados por ronda por jugador
- Máximo 2 agentes eliminados de mi equipo en toda la partida

**Añadir estados:**
```javascript
const [agentesEncarceladosEstaRonda, setAgentesEncarceladosEstaRonda] = useState(0);
const [eliminadosPorJ1, setEliminadosPorJ1] = useState(0);
const [eliminadosPorJ2, setEliminadosPorJ2] = useState(0);
```

**En la función finalizarTurno, resetear:**
```javascript
setAgentesEncarceladosEstaRonda(0);
```

**Al encarcelar:**
```javascript
if (agentesEncarceladosEstaRonda >= 2) {
  alert('Ya has encarcelado2 agentes esta ronda');
  return;
}
setAgentesEncarceladosEstaRonda(prev => prev + 1);
```

**Al eliminar:**
```javascript
const eliminadosCount = turnoActual === 1 ? eliminadosPorJ1 : eliminadosPorJ2;
if (eliminadosCount >= 2) {
  alert('Ya has eliminado 2 agentes. No puedes eliminar más.');
  return;
}
if (turnoActual === 1) setEliminadosPorJ1(prev => prev + 1);
else setEliminadosPorJ2(prev => prev + 1);
```

### 5. ✅ Hacer que los infiltrados sean seleccionables
**Estado:** Ya implementado en cambios anteriores
**Verificar:** Los infiltrados deben aparecer en la sección "TUS INFILTRADOS" y ser clicables

### 6. ❌ Eliminar botones del menú de pausa
**Eliminar:** 
- Botón "VER HISTORIAL" (ahora está en el header)
- Botón "VER MIS INFILTRADOS" (ahora está en el header)

**Menú de pausa simplificado:**
```javascript
<div className="space-y-4">
  <button
    onClick={() => setMostrarMenuPausa(false)}
    className="w-full bg-blue-600 hover:bg-blue-700 text-white font-bold py-3 px-4 rounded-lg"
  >
    CONTINUAR
  </button>
  <button
    onClick={reiniciarJuego}
    className="w-full bg-red-600 hover:bg-red-700 text-white font-bold py-3 px-4 rounded-lg"
  >
    REINICIAR JUEGO
  </button>
</div>
```

## ARCHIVO INCOMPLETO
El archivo actual termina abruptamente en la línea 482. Necesitas completarlo con:
1. Todas las pantallas del juego (cambio_turno, juego, victoria)
2. El export default del componente

Puedes usar el código completo que te proporcioné anteriormente como referencia.

## PRIORIDAD DE IMPLEMENTACIÓN:
1. Completar el archivo con todas las pantallas faltantes
2. Añadir pantalla de transición (cambio #1)
3. Mover botones al header (cambio #2)
4. Filtrar historial (cambio #3)
5. Implementar límites (cambio #4)
6. Simplificar menú pausa (cambio #6)
