# Research: sources/gcc/gcc/config/bfin/bfin-modes.def

## Purpose
`bfin-modes.def` declares target-specific machine modes for the Blackfin backend. It extends GCC's mode system with Blackfin accumulator and vector modes that are not covered by generic scalar modes alone.

## Important APIs/Data Structures
- `PARTIAL_INT_MODE (DI, 40, PDI)`: defines `PDImode`, a 40-bit partial integer mode used for accumulators.
- `VECTOR_MODE (INT, PDI, 2)`: defines a two-lane vector over `PDImode`, used for paired accumulator operations.
- `VECTOR_MODE (INT, HI, 2)`: defines `V2HI`.
- `VECTOR_MODE (INT, SI, 2)`: defines `V2SI`.

## Control Flow
- There is no runtime control flow here; the file is declarative input to GCC's mode-generation machinery.
- During build generation, GCC consumes these macros to synthesize mode enums, properties, and helper tables used by the backend.

## Dependencies
- Depends on GCC's standard mode-definition infrastructure and build process for `.def` files.
- The comments tie `PDImode` and its vector form to Blackfin accumulator and vector-multiply behavior.

## Integration Points
- Consumed heavily by [`bfin.cc`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/config/bfin/bfin.cc), which explicitly handles `PDImode`, `V2PDImode`, and `V2HImode` in register-class checks, builtin expansion, and copy/trampoline logic.
- Also informs the Blackfin machine description and builtin type construction.

## Risks
- Mode definitions are foundational. Any width or class change would ripple through register allocation, instruction predicates, builtin lowering, and ABI-visible behavior.
- `PDImode` is unusual because it is partial-width; mistakes around it are easy to make in generic code paths expecting normal integral widths.

## Test/Build Signals
- Build signal: success is primarily that GCC's generated mode tables compile and that backend references to `PDImode`/`V2HImode` resolve.
- Good coverage includes builtin expansion tests and register-mode legality tests that exercise accumulator-specific modes.
