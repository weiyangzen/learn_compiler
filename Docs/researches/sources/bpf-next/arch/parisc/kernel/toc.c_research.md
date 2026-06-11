# Research: sources/bpf-next/arch/parisc/kernel/toc.c

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/toc.c`
- Purpose/integration: High-priority TOC/NMI-like crash capture path that reads PIM state from firmware, converts it into `pt_regs`, serializes console dumping, optionally enters KGDB, and forces reboot.
- Key symbols/deps/risks/study notes: `toc20_to_pt_regs()`, `toc11_to_pt_regs()`, `toc_intr()`, `setup_toc()` depend on PDC PIM calls, per-CPU `toc_stack`, `show_regs()`, and firmware vector registration in `PAGE0`. The critical study point is the firmware checksum/registration handshake; operationally, secondaries spin forever after dumping while CPU0 delays then reboots.
