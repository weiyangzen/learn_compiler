# Research: sources/gcc/gcc/config/riscv/riscv-ext-ventana.def

## Purpose
This file adds the Ventana conditional-operations vendor extension to the shared RISC-V extension registry.

## Important APIs/Data Structures
- One `DEFINE_RISCV_EXT(...)` entry for `xventanacondops`.
- Metadata fields specify version `1.0`, no dependencies, `FLAG_GROUP` = `xventana`, and unallocated feature-bit positions.

## Control Flow
No runtime control flow exists here. The macro invocation is consumed by the extension generator.

## Dependencies
The file depends on `DEFINE_RISCV_EXT` from `riscv-ext.def`. It also aligns with `riscv-opts.h`, which defines `TARGET_ZICOND_LIKE` as `TARGET_ZICOND || (TARGET_XVENTANACONDOPS && TARGET_64BIT)`.

## Integration Points
- Makes the Ventana extension name available to architecture parsing and generated target flags.
- Indirectly participates in conditional-operation capability checks through the target option macro that treats it as `zicond`-like on RV64.

## Risks
Because other logic treats this vendor extension as semantically similar to `zicond`, naming or enablement drift would affect conditional-operation code generation decisions. Feature-bit placeholders again mean no completed external bit mapping.

## Test/Build Signals
The file asks for `make riscv-regen` after updates. Regressions would surface through stale generated extension metadata or wrong behavior for code paths gated by `TARGET_XVENTANACONDOPS`.
