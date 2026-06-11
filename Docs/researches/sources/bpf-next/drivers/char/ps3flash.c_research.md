# Research: sources/bpf-next/drivers/char/ps3flash.c

Source group: `group-001087-40325d1869c8`
Grouped report: `Docs/researches/groups/group-001087-40325d1869c8_research.md`

## `sources/bpf-next/drivers/char/ps3flash.c`
- Purpose: PS3 flash-ROM storage driver exposing a misc device and separate in-kernel flash ops over the PS3 storage bus.
- Important symbols: `struct ps3flash_private` with bounce-buffer cache state (`chunk_sectors`, `tag`, `dirty`); `ps3flash_fetch()` and `ps3flash_writeback()` manage cached chunks; `ps3flash_read`/`ps3flash_write` support both user and kernel buffers; `ps3flash_interrupt()` completes async LV1 operations.
- Dependencies/configuration: depends on PS3 storage abstractions (`ps3_storage_device`, `ps3stor_*`, `ps3_os_area_flash_register`), a preexisting global bounce buffer, and hypervisor async status calls.
- Integration role: probe validates flash-region alignment to `FLASH_BLOCK_SIZE`, initializes cached chunking over the shared bounce buffer, registers `/dev/ps3flash`, and exposes synchronous kernel ops for OS-area consumers.
- Risks/study notes: only one flash device is supported globally (`ps3flash_dev` singleton); user writes are buffered and only guaranteed persistent on flush/fsync/close, while kernel writes force immediate writeback; cache correctness hinges on `tag`/`dirty` transitions under the private mutex.
