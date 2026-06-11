# Research: sources/bpf-next/drivers/block/amiflop.c

Source group: `group-001059-fbe6b016ecc4`
Grouped report: `Docs/researches/groups/group-001059-fbe6b016ecc4_research.md`

## `sources/bpf-next/drivers/block/amiflop.c`
Purpose: Amiga floppy block driver, including low-level CIA/custom-chip control, MFM encode/decode, formatting, and blk-mq request handling.

Important symbols/configuration: extensive hardware bit definitions; drive/media descriptors `fd_drive_type`, `fd_data_type`, per-drive state `amiga_floppy_struct`; synchronization via `fdc_busy`, wait queues, timers, and `amiflop_lock`; format paths `amiga_read/write`, `dos_read/write`; block entry points `amiflop_queue_rq`, `floppy_open/release/ioctl/check_events`; init through `amiga_floppy_probe`.

Dependencies/integration: depends on Amiga platform headers/hardware registers, platform driver probing, IRQs (`IRQ_AMIGA_DSKBLK`, `IRQ_AMIGA_CIAA_TB`), chip RAM allocation, and blk-mq disk registration.

Risks: large amount of legacy, timing-sensitive, interrupt/timer-driven hardware code; many globals and mixed locking styles; raw buffer/ioctl paths trust sizes heavily; request handling is serialized with `spin_trylock_irq`, so contention returns `BLK_STS_DEV_RESOURCE`.

Study notes: writes are track-buffered and deferred by timers; both Amiga-native and MS-DOS floppy layouts are encoded/decoded in-driver.
