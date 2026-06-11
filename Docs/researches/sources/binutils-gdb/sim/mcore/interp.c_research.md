# Research: sources/binutils-gdb/sim/mcore/interp.c

Source group: `group-000628-a6e1cfe9ea0d`
Grouped report: `Docs/researches/groups/group-000628-a6e1cfe9ea0d_research.md`

## `sources/binutils-gdb/sim/mcore/interp.c`
- Purpose: full instruction interpreter, runtime setup, register access shims, syscall/trap glue, and inferior initialization for the Motorola MCore simulator.
- Important symbols/configuration: `step_once` is the decode/execute loop; `set_initial_gprs` establishes ABI-visible startup state; `handle_trap1`, `util`, and `process_stub` map monitor/syscall behavior; register macros alias active GPRs/control regs and carry-bit operations.
- Dependencies/integration: depends on `mcore-sim.h`, simulator core APIs (`sim_core_read/write_*`, event loop, module/state allocation), BFD start address, and callback syscall map `cb_mcore_syscall_map`; installs custom PC/register fetch/store hooks in `sim_open`.
- Risks/study notes: the interpreter is monolithic and macro-heavy, so correctness is tied to side effects on `pc`, `needfetch`, and carry macros; `LAST_VALID_CREG` comment says only `0..12` implemented but bounds check allows up to `31`; some behaviors are explicitly unimplemented or warning-only (`stop`, `wait`, `doze`, `printf`, `scanf`).
