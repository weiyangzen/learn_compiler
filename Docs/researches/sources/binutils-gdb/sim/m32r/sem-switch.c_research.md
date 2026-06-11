# Research: sources/binutils-gdb/sim/m32r/sem-switch.c

Source group: `group-000624-985f2fa1c384`
Grouped report: `Docs/researches/groups/group-000624-985f2fa1c384_research.md`

## `sources/binutils-gdb/sim/m32r/sem-switch.c`
- Purpose: machine-generated switch/computed-goto execution engine for `m32rbf` instruction semantics. `DEFINE_LABELS` populates per-instruction jump labels in `CPU_IDESC`; `DEFINE_SWITCH` emits the threaded dispatch loop and one case block per instruction.
- Important symbols/config: `FAST_P` disables result tracing; `WITH_SCACHE_PBB` switches between direct threaded stepping via `SEM_ARGBUF(vpc)->semantic.sem_case` and the regular dispatch path; `SEM_NEXT_VPC`, `SEM_BRANCH_INIT/FINI`, `SEM_BRANCH_VIA_CACHE/ADDR`, and `abuf->written` control control-flow and side-effect metadata.
- Dependencies: `CPU_IDESC`, `ARGBUF`, `SEM_ARG`, `SIM_CPU`, `CGEN_TRACE_RESULT`, arithmetic helpers (`ADDSI`, `SUBCSI`, `LTUSI`, etc.), memory helpers (`GETMEM*`, `SETMEM*`), and simulator hooks like `m32rbf_pbb_*`, `sim_engine_invalid_insn`, and `m32r_trap`.
- Integration role: this is a hot-path interpreter backend. It mutates core architectural state directly: general registers (`CPU(h_gr[..])`), condition flag (`CPU(h_cond)`), control registers (`GET_H_CR`/`SET_H_CR`), accumulator (`GET_H_ACCUM`/`SET_H_ACCUM`), PSW state, lock state, and memory.
- Risks: correctness depends on generated consistency between decode field layouts (`sfmt_*`) and case bodies. Branch/link semantics are subtle: instruction size varies between 2 and 4 bytes, some link targets align with `ANDSI(pc, -4)`, and `abuf->written` bits are part of downstream profiling/model decisions. `lock`/`unlock` expose only simulator-local lock state visible here, so any atomicity guarantees depend on surrounding infrastructure not shown in this snippet.
- Study notes: visible instruction families include ALU ops, compare/branch, loads/stores, MAC/accumulator ops, control-register moves, trap/return, saturating accumulator ops (`rac`, `rach`), and bit operations (`bset`, `bclr`, `btst`). When tracing behavior, use the case bodies as the authoritative executable semantics.
