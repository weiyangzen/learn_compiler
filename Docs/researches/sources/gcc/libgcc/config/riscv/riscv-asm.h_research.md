# Research: sources/gcc/libgcc/config/riscv/riscv-asm.h

## Purpose
This header centralizes common RISC-V assembly macros for libgcc, including function annotations, hidden aliases, GNU property-note emission, and optional landing-pad support for control-flow integrity extensions.

## Important APIs/Data Structures
- Function macros: `FUNC_BEGIN`, `FUNC_END`, `FUNC_ALIAS`, `FUNC_TYPE`, `FUNC_SIZE`.
- Hidden-target helpers: `HIDDEN_JUMPTARGET`, `HIDDEN_DEF`.
- GNU property note macros: `GNU_PROPERTY`, `FEATURE_1_AND`, `FEATURE_1_FCFI`, `FEATURE_1_BCFI`.
- CFI-related landing pad helpers: `SET_LPAD`, `LPAD`.

## Control Flow
- Pure macro layer.
- If `__riscv_zicfilp` or `__riscv_zicfiss` is enabled, it emits a `.note.gnu.property` section declaring supported feature bits.
- If `__riscv_zicfilp` is enabled, `FUNC_BEGIN` inserts an `lpad` sequence via `LPAD` and `SET_LPAD`.

## Dependencies
- Depends on assembler support for ELF note sections and RISC-V extension instructions like `lpad`.
- Conditional on compile-time extension macros.

## Integration Points
- Included by nearly every RISC-V assembly helper in libgcc.
- Carries feature metadata that downstream loaders/tooling can inspect.

## Risks
- Incorrect property-note emission would misdescribe object capabilities.
- Landing-pad macro changes affect all protected entry points at once.

## Test/Build Signals
- Build success across RV32/RV64 and extension combinations is the primary signal.
- Secondary validation includes inspecting emitted ELF notes and symbols.
