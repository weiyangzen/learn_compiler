# Research: sources/bpf-next/drivers/tty/serial/sunsab.h

Source group: `group-003389-183dac927102`
Grouped report: `Docs/researches/groups/group-003389-183dac927102_research.md`

## `sources/bpf-next/drivers/tty/serial/sunsab.h`
Pure hardware description header for the SAB82532 async block. It defines separate read/write/read-write register layouts, the packed IRQ-status union, and the large constant set for CMDR/MODE/CCR/ISR/IMR/PVR/etc. used by `sunsab.c` to program the chip directly. Its integration role is register ABI and bitfield vocabulary rather than policy. Study notes: semantics differ by access direction at the same offsets, and the layout assumes byte-accurate struct placement without explicit packing annotations, so it is tightly coupled to the expected compiler/kernel ABI.
