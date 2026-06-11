# Research: sources/binutils-gdb/sim/bfin/bfin-sim.h

Source group: `group-000595-f25bb8eb84f5`
Grouped report: `Docs/researches/groups/group-000595-f25bb8eb84f5_research.md`

## `sources/binutils-gdb/sim/bfin/bfin-sim.h`
Purpose: architectural state definition and macro layer for the Blackfin simulator. It centralizes register layout, ASTAT encoding/decoding, memory access wrappers, trace hooks, and small ABI constants.

Important symbols/configuration: fixed-width aliases (`bu32`, `bs40`, etc.), `struct bfin_cpu_state`, register macros (`DREG`, `PREG`, `AXREG`, `PCREG`, etc.), ASTAT bit definitions and `SET_ASTAT*`, memory wrappers (`GET_*`, `PUT_*`, `IFETCH`), cycle/parallel state macros (`INSN_LEN`, `PARALLEL_GROUP`, `CYCLE_DELAY`), and memory layout constants such as `BFIN_CORE_MMR_BASE`.

Dependencies: `machs.h`, simulator core APIs/macros (`CPU_STATE`, `sim_core_*` via transitive includes), MMU helpers (`mmu_check_addr`, `mmu_process_fault`), and trace support from `dv-bfin_trace.h`.

Integration role: every emulator and device file uses this header to read/write architectural state and memory consistently. It is the contract between instruction emulation and peripheral/MMU logic.

Risks: macros have side effects and assume a live `cpu` symbol in scope; pointer comparisons inside `SET_ASTATREG` are unusual but intentional for mirrored `ac0_copy`/`v_copy`. `bu40`/`bs40` are stored in 64-bit types, so callers must preserve masking discipline.

Study notes: map `struct bfin_cpu_state` fields to the Blackfin programmer’s model first. Then inspect `SET_ASTAT`, `SET_ASTATREG`, and `GET/PUT` wrappers, since most behavior in `bfin-sim.c` is expressed through them.
