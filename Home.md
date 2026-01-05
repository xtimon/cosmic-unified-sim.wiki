# Unified Cosmological Simulation Framework

A comprehensive Python library for cosmological simulations combining:
- **Quantum mechanics** and emergence
- **N-body** celestial dynamics
- **Coherence** evolution
- **Matter genesis** in early universe
- **Holographic** information analysis

## Quick Links

### Getting Started
- [Installation](installation)
- [Quick Start Guide](quickstart)

### Tutorials
- [Quantum Basics](tutorials-quantum_basics)
- [N-Body Simulation](tutorials-nbody_simulation)
- [Coherence Evolution](tutorials-coherence_evolution)
- [Custom Integrators](tutorials-custom_integrators)
- [Visualization Guide](tutorials-visualization_guide)
- [GPU Acceleration](tutorials-gpu_acceleration)

### API Reference
- [Quantum Module](api-quantum)
- [Cosmic Module](api-cosmic)
- [Coherence Module](api-coherence)
- [Genesis Module](api-genesis)
- [Holographic Module](api-holographic)
- [Core Utilities](api-core)

### Development
- [Contributing](contributing)
- [Changelog](changelog)

## Installation

```bash
pip install cosmic-unified-sim

# With GPU support
pip install cosmic-unified-sim[gpu-cuda]
```

## Basic Example

```python
from sim import QuantumFabric, NBodySimulator, CoherenceModel

# Quantum simulation
qf = QuantumFabric(num_qubits=3)
qf.apply_hadamard(0)
qf.apply_entanglement_operator([(0, 1), (1, 2)])
print(f"Entanglement entropy: {qf.get_entanglement_entropy():.4f}")

# N-body simulation  
from sim.cosmic import SystemPresets
presets = SystemPresets()
bodies = presets.create_earth_moon_system()
sim = NBodySimulator(bodies)
times, states = sim.simulate(t_span=(0, 30*24*3600), n_points=1000)
```

## Links

- [PyPI Package](https://pypi.org/project/cosmic-unified-sim/)
- [GitHub Repository](https://github.com/xtimon/cosmic-unified-sim)
- [Full Documentation](https://cosmic-unified-sim.readthedocs.io/)
