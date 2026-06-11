# Research: sources/binutils-gdb/sim/rx/fpu.c

Source group: `group-000641-0dd236f04554`
Grouped report: `Docs/researches/groups/group-000641-0dd236f04554_research.md`

## `sources/binutils-gdb/sim/rx/fpu.c`
- Purpose: software emulation of RX single-precision floating-point operations and conversions.
- Important symbols/config: FP classification and decomposition (`FP_Parts`, `fp_explode`, `fp_implode`); FPSW exception propagation `fp_raise`; operation helpers `rxfp_add/sub/mul/div/cmp`; integer conversions `rxfp_ftoi`/`rxfp_itof`; special-case tables for IEEE-style exceptional operands.
- Dependencies/integration: reads/writes `regs.r_fpsw` flags from global RX CPU state; exposed through `fpu.h` for instruction semantics elsewhere.
- Risks/study notes: host `double` bit layout is asserted at runtime, so portability assumes IEEE-754 binary64; denormal handling is simplified by `FPSWBITS_DN`; exception tables are central to correctness and worth studying before changing arithmetic behavior.
