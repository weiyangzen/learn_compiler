# Research: sources/binutils-gdb/gdb/sim-regno.h

Source group: `group-000353-8ef49a53913c`
Grouped report: `Docs/researches/groups/group-000353-8ef49a53913c_research.md`

## `sources/binutils-gdb/gdb/sim-regno.h`
Purpose: documents the contract for mapping GDB register numbers to simulator register numbers.

Important symbols: `enum sim_regno` defines sentinel values `SIM_REGNO_DOES_NOT_EXIST` and `LEGACY_SIM_REGNO_IGNORE`; `one2one_register_sim_regno` is declared as the trivial mapper.

Dependencies: used by architecture code that integrates with simulators, such as SH’s custom `register_sim_regno` handling.

Integration role: gives `gdbarch_register_sim_regno` implementations a common convention for absent or ignored registers.

Risks: distinction between “does not exist” and legacy ignore is subtle but semantically important for simulator integration.

Study notes: tiny header, but relevant when reading `sh_dsp_register_sim_regno` and `sh_sh2a_register_sim_regno` in `sh-tdep.c`.
