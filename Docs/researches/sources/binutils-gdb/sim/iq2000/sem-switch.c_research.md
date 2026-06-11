# Research: sources/binutils-gdb/sim/iq2000/sem-switch.c

Source group: `group-000619-fd996f31d0fb`
Grouped report: `Docs/researches/groups/group-000619-fd996f31d0fb_research.md`

## `sources/binutils-gdb/sim/iq2000/sem-switch.c`
Purpose: machine-generated IQ2000 semantic dispatcher using a big threaded/switch execution loop. It maps decoded instruction IDs to per-instruction behavior and supports both fast and full execution paths.

Important symbols/configuration: `DEFINE_LABELS` populates `CPU_IDESC(...).sem_fast_lab/sem_full_lab`; `DEFINE_SWITCH` emits the execution loop; `FAST_P` strips tracing; `WITH_SCACHE_PBB` changes control flow to direct handler chaining; macros like `SEM_NEXT_VPC`, `SEM_BRANCH_*`, `GET_H_GR`/`SET_H_GR`, `GETMEM*`/`SETMEM*` do most architectural work.

Dependencies: `sim-main.h`-provided CPU/memory helpers, CGEN runtime macros, per-basic-block helpers such as `iq2000bf_pbb_begin/chain/cti_chain`, and exception helpers `do_break`, `do_syscall`, `sim_engine_invalid_insn`.

Integration role: hot-path executor for the IQ2000 simulator. It is the switch-form counterpart to `sem.c`’s function-form semantics and is selected by generated main-loop code when switch dispatch is enabled.

Risks: many visible non-core instructions are stubbed as `((void) 0); /*nop*/`, so decode coverage may exceed behavioral coverage; `add`/`addu` and `sub`/`subu` currently share the same arithmetic macro, so signed-overflow distinctions are not visible here; heavy macro indirection makes debugging and auditing branch-delay behavior difficult.

Study notes: implemented visible behavior covers arithmetic/logical ops, branches/jumps with likely/delay-slot handling, loads/stores, `break`/`syscall`, and some IQ2000-specific byte/word merge ops (`ado16`, `ram`, `mrgb`, `bmb*`, `ldw`, `sdw`). `abuf->written` tracks side effects for some ops, especially branches and compare/set instructions.
