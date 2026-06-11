# Research: sources/bpf-next/arch/mips/rb532/setup.c

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/rb532/setup.c`
- Purpose: board-level machine setup: restart/halt hooks, PCI register mapping, and a small amount of host bridge configuration.
- Key symbols: exported `pci_reg`, `rb_machine_restart()`, `rb_machine_halt()`, `plat_mem_setup()`, `get_system_type()`.
- Dependencies/integration: maps `PCI0_BASE_ADDR`, clears bits in `pci_reg->pcic`, optionally unmasks PCI interrupts via `epld_mask`, sets `_machine_restart`, `_machine_halt`, and `pm_power_off`.
- Risks/study notes: the PCI config mask `0xFFFFFF7` is a magic constant and needs hardware context to interpret. The restart path jumps to the reset vector after poking `RST`, so any failure there is unrecoverable.
