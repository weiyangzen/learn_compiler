# Research: sources/bpf-next/drivers/platform/x86/intel/speed_select_if/Makefile

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/speed_select_if/Makefile`
Build wiring for the Speed Select subsystem: common core plus MMIO, PCI mailbox, MSR mailbox, and TPMI objects gated by the two Kconfig symbols. Integration is conventional kernel object aggregation; study note is that `isst_if_common.o` is the central character-device frontend shared by all backends.
