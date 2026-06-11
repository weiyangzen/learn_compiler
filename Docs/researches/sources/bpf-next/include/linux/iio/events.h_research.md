# Research: sources/bpf-next/include/linux/iio/events.h

Source group: `group-003765-66debb9ff045`
Grouped report: `Docs/researches/groups/group-003765-66debb9ff045_research.md`

## `sources/bpf-next/include/linux/iio/events.h`
Purpose: packs Industrial I/O event metadata into a stable 64-bit event code for kernel/userspace exchange.  
Important symbols: `_IIO_EVENT_CODE()` is the bit-layout primitive; `IIO_MOD_EVENT_CODE()`, `IIO_UNMOD_EVENT_CODE()`, and `IIO_DIFF_EVENT_CODE()` are the intended driver-facing constructors.  
Dependencies/integration: depends on `linux/iio/types.h` and UAPI `linux/iio/events.h`; used by drivers when pushing events through the IIO core.  
Risks/study notes: the encoding mixes `type`, `diff`, `direction`, `modifier`, `chan_type`, and channel IDs into fixed bit positions, so any misuse of differential vs non-differential arguments silently produces wrong userspace-visible IDs.
