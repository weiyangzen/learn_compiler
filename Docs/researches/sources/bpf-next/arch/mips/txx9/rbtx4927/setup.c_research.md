# Research: sources/bpf-next/arch/mips/txx9/rbtx4927/setup.c

Source group: `group-000798-49ddcce52682`
Grouped report: `Docs/researches/groups/group-000798-49ddcce52682_research.md`

## `sources/bpf-next/arch/mips/txx9/rbtx4927/setup.c`
- Purpose/integration: board-level setup for RBTX4927 and RBTX4937: clock assumptions, PCI reset/config, GPIO, restart, time, RTC/NIC/flash/DMAC/ACLC/LED device registration, and board vectors.
- Key symbols/deps: `tx4927_pci_setup()` / `tx4937_pci_setup()`, `rbtx4927_gpio_init()`, `rbtx4927_mem_setup()`, `rbtx4927_clock_init()` / `rbtx4937_clock_init()`, `rbtx4927_time_init()`, `rbtx4927_device_init()`, and exported board vectors `rbtx4927_vec` / `rbtx4937_vec`.
- Risks/study notes: PCI clock mode may be re-evaluated after a 66MHz capability scan, causing a full bus/PCIC reset and reinit. Board code assumes PROM preconfigured EBUS/SDRAM and encoded PCI divider straps.
