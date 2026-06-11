# Research: sources/binutils-gdb/sim/m32r/cpu2.c

Source group: `group-000621-87c6b3f64979`
Grouped report: `Docs/researches/groups/group-000621-87c6b3f64979_research.md`

## `sources/binutils-gdb/sim/m32r/cpu2.c`
- Purpose: generated accessor wrappers for `m32r2f` CPU state.
- Important symbols: `m32r2f_h_*_get/set` for PC, GRs, CRs, accumulators (`h_accum`, `h_accums[2]`), condition bit, PSW, backup PSWs, and lock bit.
- Dependencies: `sim-main.h` provides `SIM_CPU`/`CPU(...)`; `cgen-ops.h` supplies core CGEN helpers. The file assumes `WANT_CPU m32r2f`/`WANT_CPU_M32R2F` to select the right generated definitions.
- Integration role: these wrappers are the concrete implementations behind the cover-function declarations in `cpu2.h`, and they normalize access so external simulator code can touch register state without depending on raw struct layout.
- Risks: getters/setters are mechanically thin and do not validate `regno`; behavior for CR/PSW/accumulator access still depends on handler macros invoked by `GET_H_CR`, `SET_H_CR`, `GET_H_ACCUM`, etc.
- Study notes: unlike plain `h_pc`/`h_gr`, some state is intentionally mediated through handler macros, so these functions are not all equivalent direct loads/stores.
