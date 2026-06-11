# Research: sources/bpf-next/drivers/auxdisplay/hd44780_common.h

Source group: `group-001052-3aebeba01aa9`
Grouped report: `Docs/researches/groups/group-001052-3aebeba01aa9_research.md`

## `sources/bpf-next/drivers/auxdisplay/hd44780_common.h`
Purpose: shared private header for HD44780-family drivers. It defines defaults for buffer/hardware widths and `struct hd44780_common`, which carries geometry, mode flags, transport function pointers, and backend-private storage.

Dependencies/integration: consumed by `hd44780.c` and `panel.c`, while `charlcd.h` provides the public-facing half. Study notes: `hd44780_common.h` is effectively the transport/controller seam; most bugs in backends will show up as bad initialization of this struct.
