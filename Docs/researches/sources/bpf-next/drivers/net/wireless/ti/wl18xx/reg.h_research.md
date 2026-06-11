# Research: sources/bpf-next/drivers/net/wireless/ti/wl18xx/reg.h

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl18xx/reg.h`
Defines wl18xx memory-map constants, partition base addresses, top/boot/work registers, PLL/clock programming registers, fuse-field masks, mailbox/status addresses, chip IDs, interrupt trigger bits, PLT marker value, and board/component enums. Integration role is low-level hardware documentation encoded as constants for `main.c` boot/setup and `io.c` register access. Risks/study notes: many constants are magic values with hardware sequencing implications; changing them is effectively silicon bring-up work, not ordinary driver refactoring.
