# Research: sources/binutils-gdb/sim/cris/mloop.in

Source group: `group-000606-f1ae2e8a2494`
Grouped report: `Docs/researches/groups/group-000606-f1ae2e8a2494_research.md`

## `sources/binutils-gdb/sim/cris/mloop.in`
- Purpose: shell-template source used by `genmloop.sh`/`CGEN_GEN_MLOOP` to generate CRIS simulator execution loops and helper code for different execution modes (`simple`, `scache`, `pbb`, `full`, `fast`).
- Important symbols in generated C: `extract` wraps `@cpu@_decode`, `@cpu@_fill_argbuf`, and trace/profile setup; `execute` dispatches to semantic function pointers or generated semantic switches; the `xinit` fragment injects `@cpu@_specific_init(current_cpu)` when semantic tables are not initialized.
- Control flow generation: `xextract-simple`/`xextract-scache` fetch one instruction and decode it; `xextract-pbb` builds a predicted basic block, injecting before/after virtual instructions when tracing/profiling is enabled and handling delay slots; `xfull-exec-*` and `xfast-exec-*` either include `sem@cpu@-switch.c` or call `execute`.
- Dependencies: relies on many CGEN/simulator macros and conventions (`SEM_ARGBUF`, `GETIMEMUHI`, `IDESC_CTI_P`, `CGEN_ATTR_VALUE`, `PROFILE_*`, `CGEN_TRACE_*`, `SET_CTI_VPC`, `SET_INSN_COUNT`). It also assumes generated semantic switch files named `sem@cpu@-switch.c`.
- Integration role: this template shapes the runtime fetch/decode/execute loop used by generated CRIS main-loop C files. It is where per-CPU decode and semantics are connected to profiling, tracing, and delay-slot handling.
- Risks: this is meta-code, so errors manifest in generated C rather than here directly. It embeds CRIS-specific assumptions such as calling `@cpu@_specific_init`, handling virtual before/after instructions, and treating `bcc .+2` as a zero-instruction exit case to avoid runaway execution.
- Study notes: read the `xsupport` and `xextract-pbb` branches first; they explain most of the runtime behavior that the generated `mloopv*.c` files will contain.
