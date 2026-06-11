# Research: sources/bpf-next/include/uapi/linux/tty_flags.h

Source group: `group-003882-36b6e683c50c`
Grouped report: `Docs/researches/groups/group-003882-36b6e683c50c_research.md`

## `sources/bpf-next/include/uapi/linux/tty_flags.h`
Exports bit positions and masks for legacy serial/tty async flags. `ASYNCB_*` indices, `ASYNC_*` masks, and convenience masks like `ASYNC_FLAGS`, `ASYNC_USR_MASK`, and `ASYNC_SPD_MASK` define the ABI shared with serial configuration structures. It is split between user-visible and `#ifndef __KERNEL__` legacy internal flags, reflecting long-lived compatibility baggage. Risk is misunderstanding deprecated/defunct bits: comments explicitly mark obsolete flags and note kernel-only migration to `TTY_PORT_` flags.
