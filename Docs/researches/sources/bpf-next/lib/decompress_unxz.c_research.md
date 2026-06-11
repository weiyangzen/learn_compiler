# Research: sources/bpf-next/lib/decompress_unxz.c

Source group: `group-003968-70edf319f575`
Grouped report: `Docs/researches/groups/group-003968-70edf319f575_research.md`

## `sources/bpf-next/lib/decompress_unxz.c`
- Purpose: XZ decompression wrapper with both single-call and streaming modes, plus substantial preboot support.
- Important symbols: `unxz`, preboot `__decompress`, `XZ_IOBUF_SIZE`, preboot-local `memeq`, `memzero`, `memmove`, and direct inclusion of decoder sources under `XZ_PREBOOT`.
- Dependencies/configuration: `STATIC` implies `XZ_PREBOOT`, internal CRC32, and architecture-specific BCJ filter selection; linked mode uses `<linux/xz.h>` APIs.
- Integration role: selects `xz_dec_init(XZ_SINGLE)` when both full input and full output are available, else `XZ_DYNALLOC`; manages fill/flush loops via `struct xz_buf`; tracks consumed input in `in_used`.
- Risks/study notes: the long top comment is operationally important because it documents in-place decompression safety assumptions; preboot mode replaces allocator and memory helpers, so behavior is partly architecture-boot-environment glue.
