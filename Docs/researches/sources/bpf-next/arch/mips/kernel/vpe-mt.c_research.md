# Research: sources/bpf-next/arch/mips/kernel/vpe-mt.c

Source group: `group-000790-b869ddd318a1`
Grouped report: `Docs/researches/groups/group-000790-b869ddd318a1_research.md`

## `sources/bpf-next/arch/mips/kernel/vpe-mt.c`
- Purpose: runtime control path for starting/stopping/freeing MIPS MT VPEs/TCs plus sysfs/class/chardev setup for the VPE loader.
- Important symbols/config: `vpe_run()`, `cleanup_tc()`, exported `vpe_alloc()/vpe_start()/vpe_stop()/vpe_free()`, sysfs attrs `kill` and `ntcs`, `vpe_module_init()/exit()`. Uses MT control registers (`VPECONF0_*`, `TCSTATUS_*`, `MVPCONTROL_VPC`).
- Dependencies/integration: builds on abstractions from `asm/vpe.h` and shared state in `vpe.c`; manipulates hardware MT state with `dmt()/dvpe()/evpe()/emt()/settc()` and notifies registered `vpe_notifications`.
- Risks/study notes: many paths depend on interrupt disable + MT/VPE config-state sequencing; incorrect ordering could start an already-active TC or corrupt MT state. `vpe_stop()`/`vpe_free()` assume list contents exist; list handling deserves care.
