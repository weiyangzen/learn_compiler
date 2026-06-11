# Research: sources/bpf-next/drivers/staging/nvec/Makefile

Source group: `group-003342-c9f9c30c70ee`
Grouped report: `Docs/researches/groups/group-003342-c9f9c30c70ee_research.md`

## `sources/bpf-next/drivers/staging/nvec/Makefile`
- Purpose: build rules for NVEC parent and child modules.
- Key config: maps each Kconfig symbol to a single object file (`nvec.o`, `nvec_kbd.o`, `nvec_ps2.o`, `nvec_power.o`, `nvec_paz00.o`).
- Integration: the parent and children are separate modules/drivers, despite sharing headers and runtime linkage through MFD.
- Study notes: no library-style shared object; cross-driver ABI is just `nvec.h` and platform/MFD registration names.
