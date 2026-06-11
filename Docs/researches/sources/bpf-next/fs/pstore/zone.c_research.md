# Research: sources/bpf-next/fs/pstore/zone.c

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/pstore/zone.c`
- Purpose: implements `pstore/zone`, an intermediate backend that manages several in-memory zones and flushes/reconstructs them against a single storage backend.
- Important symbols: storage headers `struct psz_buffer` and `struct psz_kmsg_header`; runtime `struct pstore_zone` and global `struct psz_context`; write/recovery/erase/read machinery `psz_zone_write()`, `psz_recovery()`, `psz_pstore_write()`, `psz_pstore_read()`, `register_pstore_zone()`.
- Dependencies/config: depends on `linux/pstore_zone.h`, delayed work for background flushing, pstore core registration, and optional backend `panic_write`.
- Integration role: abstraction layer used by block backends and other persistent-storage providers to present pstore record classes without each backend reinventing circular-buffer/recovery logic.
- Risks: the visible `check_size` macro looks wrong, using `info->name` where numeric fields are expected, which is a strong red flag for correctness/compileability; recovery and dirty-flush logic is stateful and must handle normal boot, panic, and broken-zone retries differently.
- Study notes: separate the two data models: `zone->buffer` is current writable state, `zone->oldbuf` is recovered pre-erase data exposed to readers; kmsg zones also carry a second header with reason/count/compression metadata.
