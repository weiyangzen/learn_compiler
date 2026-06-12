# Research: sources/gcc/gcc/config/pru/pru-opts.h

## Purpose
This header defines PRU-specific option-state enumerations shared across the target backend, most notably the ABI variant selector.

## Important APIs/Data Structures
- `enum pru_abi { PRU_ABI_GNU, PRU_ABI_TI }`.

## Control Flow
- The enum is consumed by PRU option parsing and by later backend logic such as the TI ABI validation pass gate (`pru_current_abi == PRU_ABI_TI`).

## Dependencies
- Included by PRU backend sources that need a stable ABI discriminator.

## Integration Points
- Shared compile-time contract between option handling and target passes/code generation.

## Risks
- Small file, but enum ordering/naming becomes part of internal option-state assumptions.

## Test/Build Signals
- Backend compile success and any PRU option tests involving `-mabi=` are the natural validation points.
