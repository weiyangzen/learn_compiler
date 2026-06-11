# Research: sources/binutils-gdb/sim/m32r/cpux.c

Source group: `group-000621-87c6b3f64979`
Grouped report: `Docs/researches/groups/group-000621-87c6b3f64979_research.md`

## `sources/binutils-gdb/sim/m32r/cpux.c`
- Purpose: generated accessor wrappers for `m32rxf` CPU state, structurally parallel to `cpu2.c`.
- Important symbols: `m32rxf_h_*_get/set` for PC, GRs, CRs, `h_accum`, `h_accums[2]`, condition bit, PSW, backup PSWs, and lock.
- Dependencies: `sim-main.h`, `cgen-ops.h`, and the `WANT_CPU m32rxf` family selection defines.
- Integration role: provides the callable register/state API promised by `cpux.h` while preserving handler-mediated access for CR/PSW/accumulator fields.
- Risks: same generated thin-wrapper risks as `cpu2.c`: no visible register-number validation and hidden semantics inside handler macros.
- Study notes: this file is almost a family rename of `cpu2.c`; meaningful behavior differences live in the headers and semantics, not here.
