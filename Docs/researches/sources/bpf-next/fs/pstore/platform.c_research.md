# Research: sources/bpf-next/fs/pstore/platform.c

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/pstore/platform.c`
- Purpose: core pstore platform layer that owns backend registration, panic/oops capture, optional compression, runtime refresh, and frontend activation.
- Important symbols: global backend pointer `psinfo`; module params `update_ms`, `backend`, `compress`, `kmsg_bytes`; kmsg dumper `pstore_dump()`; registration APIs `pstore_register()` / `pstore_unregister()`; decompression path `decompress_record()`.
- Dependencies/config: uses kmsg_dump, console hooks, workqueue/timer refresh, zlib compression/decompression, and feature frontends from `ftrace.c` and `pmsg.c`.
- Integration role: canonical backend multiplexer for the subsystem: once a backend registers, this layer exposes it to pstorefs, dumps kernel logs, routes console/ftrace/pmsg traffic, and schedules rescans for new records.
- Risks: panic/NMI path deliberately avoids blocking and may skip dumps if `buf_lock` is busy; compression is only intended for `PSTORE_TYPE_DMESG`; only one backend can be active; rescan timer after oops is explicitly called potentially unsafe.
- Study notes: study the write path in order: `pstore_dump()` builds `pstore_record`, optionally compresses, calls `psinfo->write`; read path reverses via backend `read()` then `decompress_record()` before `pstore_mkfile()`.
