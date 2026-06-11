# Research: sources/binutils-gdb/sim/m32r/sem2-switch.c

Source group: `group-000625-c631032a8c7e`
Grouped report: `Docs/researches/groups/group-000625-c631032a8c7e_research.md`

## `sources/binutils-gdb/sim/m32r/sem2-switch.c`

Machine-generated M32R2F simulator semantics dispatch. This file builds the instruction-to-handler mapping (`labels[]` under `DEFINE_LABELS`) and the main semantic switch (`DEFINE_SWITCH`) that executes decoded instructions by reading operands from `ARGBUF`, updating CPU/memory state, and advancing or redirecting `vpc`.

Important symbols and configuration:
- `DEFINE_LABELS` populates `CPU_IDESC(...).sem_fast_lab` or `.sem_full_lab` for computed-goto dispatch.
- `DEFINE_SWITCH` emits the interpreter body; `FAST_P` disables `CGEN_TRACE_RESULT`, favoring speed over tracing/profiling.
- `WITH_SCACHE_PBB` / `WITH_SCACHE_PBB_M32R2F` select chained basic-block execution via `m32r2f_pbb_*` helpers instead of returning to the main loop.
- Core execution macros: `SEM_SEM_ARG`, `SEM_ARGBUF`, `SEM_NEXT_VPC`, `SEM_BRANCH_INIT/FINI`, `SEM_BRANCH_VIA_CACHE`, `SEM_BRANCH_VIA_ADDR`, `SEM_SKIP_INSN`, `CPU(...)`, `GETMEM*`, `SETMEM*`, `GET_H_CR`, `SET_H_CR`, `GET_H_ACCUMS`, `SET_H_ACCUMS`.
- Operand decoding is format-driven via `abuf->fields.sfmt_*`; `FLD(...)` aliases the active decoded format. Parallel forms additionally use `par_exec->operands.sfmt_*` through `OPRND(...)`.

Dependencies and integration role:
- Depends heavily on CGEN-generated decode/attribute structures and the simulator runtime’s CPU state, memory accessors, branch helpers, and trace hooks.
- Integrates decoded instructions with execution policy: normal dispatch, fast dispatch, and parallel issue/write-back.
- Control-transfer and exception paths call out to simulator helpers such as `sim_engine_invalid_insn` and `m32r_trap`.

Visible semantic patterns:
- Arithmetic/logical ops (`ADD`, `AND`, `OR`, `XOR`, `SUB`, shifts) directly compute and write register results.
- Condition-setting ops (`ADDV`, `ADDX`, `CMP*`, `SUBV`, `SUBX`, `BTST`, `PCMPBZ`) update `CPU(h_cond)`.
- Branch/jump/link ops compute next PC via branch macros; link forms write `gr[14]` as the return register.
- Load/store ops use typed memory accessors and handle sign/zero extension explicitly.
- Multiply/accumulator instructions manipulate 64-bit accumulator state with careful masking/shifting.
- Trap/return instructions save/restore CR/PSW state and redirect control flow.
- Parallel issue is split into `INSN_PAR_*` compute phases and `INSN_WRITE_*` commit phases, with `abuf->written` bitmasks guarding conditional writes/branches.

Risks and quirks visible here:
- Generated file: manual edits are brittle and likely overwritten by CGEN regeneration.
- Semantics are macro-dense and type-sensitive; subtle bugs can hide in sign extension, truncation, and PC alignment (`ANDSI(..., -4)` appears in several control-flow cases).
- Several divide/remainder instructions simply skip the write when divisor is zero; visible code does not raise a fault.
- `SETPSW` appears to write CR0 through `SET_H_CR(0, opval)` rather than merging bits, while `CLRPSW` masks bits; behavior depends on hidden CR/PSW conventions.
- Parallel mode correctness relies on exact pairing between `PAR_` and `WRITE_` cases and correct `written` bit usage.

Study notes:
- Read this as an execution template rather than hand-written logic: each case follows decode → compute → state update → `NEXT(vpc)`.
- The clearest way to understand behavior is by comparing a normal case with its `PAR_`/`WRITE_` pair, e.g. `ADD`, `BC8`, `LOCK`, `TRAP`.
- For architecture behavior, focus on helper/macro meanings (`ADDOFSI`, `ADDCFSI`, `SEM_BRANCH_VIA_*`, `GET_H_CR`, accumulator helpers); most instruction semantics are thin wrappers around them.
