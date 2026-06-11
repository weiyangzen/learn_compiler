# Research: sources/bpf-next/drivers/gpib/agilent_82350b/agilent_82350b.h

Source group: `group-001304-ca21238ba8ae`
Grouped report: `Docs/researches/groups/group-001304-ca21238ba8ae_research.md`

## `sources/bpf-next/drivers/gpib/agilent_82350b/agilent_82350b.h`
Purpose: private definitions for the Agilent 82350B-family driver.

Important symbols: PCI IDs, BAR indices for 82350A vs 82350B layouts, `enum board_model`, and `struct agilent_82350b_priv` with embedded `tms9914_priv`, mapped BAR pointers, IRQ, mode bits, event bits, and `using_fifos`. It also defines board register offsets, bitfields for mode/event/stream/BORG behavior, and `agilent_82350b_fifo_is_halted()`.

Dependencies/integration: consumed by `agilent_82350b.c` and layered on top of `gpibP.h`, `plx9050.h`, and `tms9914.h`.

Risks/study notes: register enums encode both read/write aliases on the same offset, so callers must preserve access direction context. Static `agilent_82350b_fifo_size` is central to the accelerated path’s chunk sizing.
