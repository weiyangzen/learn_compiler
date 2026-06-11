# Research: sources/bpf-next/fs/pstore/ram_internal.h

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/pstore/ram_internal.h`
- Purpose: declares the internal persistent-RAM zone structure and APIs used by the ramoops backend.
- Important symbols: flags `PRZ_FLAG_NO_LOCK`, `PRZ_FLAG_ZAP_OLD`; `struct persistent_ram_zone` fields for mapped memory, ECC state, and saved old logs; prototypes for create/free/read/write/zap helpers.
- Dependencies/config: pulls in `linux/pstore_ram.h` for public ECC and platform definitions.
- Integration role: the contract between `ram.c` and `ram_core.c`.
- Risks: comments make locking expectations explicit: some zones are intentionally lockless for cross-CPU ftrace writes.
- Study notes: read the struct comments closely; they summarize the persistent-memory layout better than the implementation does.
