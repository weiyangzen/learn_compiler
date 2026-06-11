# Research: sources/bpf-next/arch/parisc/kernel/toc_asm.S

Source group: `group-000805-f0dae76e8b49`
Grouped report: `Docs/researches/groups/group-000805-f0dae76e8b49_research.md`

## `sources/bpf-next/arch/parisc/kernel/toc_asm.S`
- Purpose/integration: Assembly TOC handler that switches to the per-CPU TOC stack, snapshots FP state, reestablishes virtual mappings, and calls `toc_intr()`.
- Key symbols/deps/risks/study notes: `toc_handler`, `toc_handler_csum`, and `toc_handler_size` are exported so `toc.c` can register and checksum the handler in firmware tables. This code is tightly coupled to per-CPU offsets, `swapper_pg_dir`, and the checksum range ending at `toc_handler_size`; any instruction/layout drift changes the checksum contract.
