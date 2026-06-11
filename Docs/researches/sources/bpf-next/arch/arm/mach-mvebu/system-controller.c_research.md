# Research: sources/bpf-next/arch/arm/mach-mvebu/system-controller.c

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-mvebu/system-controller.c`
Purpose: system-controller utility driver for restart, SoC ID access on Armada 38x, and Armada 375 boot-address programming/workaround. Important symbols: `struct mvebu_system_controller`, per-compatible static configs, `mvebu_restart()`, `mvebu_system_controller_get_soc_id()`, `mvebu_system_controller_set_cpu_boot_addr()`, `mvebu_system_controller_init()` (`early_initcall`). Dependencies: OF matching, MMIO, SoC ID header, PMSU workaround helper. Integration role: provides the restart hook used by DT machine descriptors and an alternate CPU boot-address register path used by SMP on Armada 375. Risks/study notes: runtime behavior depends on selected `mvebu_sc` descriptor; init does not validate `of_iomap()`/resource retrieval strongly, and restart spins forever after issuing reset.
