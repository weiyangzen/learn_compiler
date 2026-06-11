# Research: sources/binutils-gdb/sim/ppc/gdb-sim.c

Source group: `group-000637-b75d8efcd23a`
Grouped report: `Docs/researches/groups/group-000637-b75d8efcd23a_research.md`

## `sources/binutils-gdb/sim/ppc/gdb-sim.c`
- Purpose: GDB-facing register access bridge for the PPC simulator.
- Important symbols: `sim_spr_register_name`, `regnum2name`, `sim_fetch_register`, `sim_store_register`.
- Core behavior: `regnum2name` maps GDB register numbers to psim register names for GPRs, FPRs, vector registers, segment registers, special registers, and all SPR numbers `0..1023`; SPR naming is delegated to `spr_is_valid`/`spr_name`.
- Dependencies: `psim.h`, `options.h`, `registers.h`, simulator callback headers, `sim/sim-ppc.h`, and the global `simulator` handle plus `psim_read_register`/`psim_write_register`.
- Integration role: this is the ABI boundary between GDB’s numeric register model and psim’s string-based register access layer.
- Risks: the giant manual switch is brittle and easy to desynchronize from register enum definitions; `length` is ignored in both fetch/store; invalid-register behavior is inconsistent (`-1` for fetch, `0` for store).
- Study notes: the file is mostly lookup plumbing. The high-value logic is at the bottom where GDB calls get turned into `psim_*_register` operations.
