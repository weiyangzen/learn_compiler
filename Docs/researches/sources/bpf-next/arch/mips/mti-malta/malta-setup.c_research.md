# Research: sources/bpf-next/arch/mips/mti-malta/malta-setup.c

Source group: `group-000794-8bf78340021e`
Grouped report: `Docs/researches/groups/group-000794-8bf78340021e_research.md`

## `sources/bpf-next/arch/mips/mti-malta/malta-setup.c`
- Purpose: Malta platform memory/setup stage after early PROM init.
- Important symbols/config: reserves standard ISA I/O regions, may enable floppy SuperIO, sets DMA coherency policy in `plat_setup_iocoherency()` for Bonito or IOCU systems, appends `pci_clock=` from board jumpers, optionally registers VGA screen info, exposes `plat_get_fdt()`, and runs `malta_dt_shim()` plus `__dt_setup_arch()` in `plat_mem_setup()`.
- Dependencies/integration: combines firmware cmdline, DT handoff, Malta board resources, PCI init, DMA model, and console/video quirks.
- Risks/study notes: coherency mode is a critical integration point; user-supplied `iobcuncached`/`debug` cmdline options alter hardware setup.
