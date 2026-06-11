# Research: sources/bpf-next/drivers/char/applicom.h

Source group: `group-001082-1326850bae7a`
Grouped report: `Docs/researches/groups/group-001082-1326850bae7a_research.md`

## `sources/bpf-next/drivers/char/applicom.h`
- Purpose: board MMIO layout and userspace/kernel shared structures for the Applicom driver.
- Important symbols: RAM offsets like `DATA_TO_PC_READY`, `RAM_TO_PC`, `RAM_FROM_PC`, `RAM_IT_TO_PC`; message structures `struct mailbox` and `struct st_ram_io`.
- Dependencies: used directly by `applicom.c`; structure layout is effectively part of the driver ABI and board firmware protocol.
- Integration role: defines the fixed byte-level contract that `ac_read()`, `ac_write()`, and `ac_ioctl()` marshal to and from board memory.
- Risks: structure packing/layout assumptions are implicit; offsets are board-protocol constants and should not be “cleaned up” without hardware validation; typo-like hex constants such as `0x010`/`0x011` are harmless but worth reading carefully.
- Study notes: `struct mailbox` is the large payload copied to/from `RAM_FROM_PC` and `RAM_TO_PC`; `struct st_ram_io` mirrors the small control/status register window.
