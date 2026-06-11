# Research: sources/bpf-next/arch/alpha/boot/misc.c

Source group: `group-000675-02e451522ca9`
Grouped report: `Docs/researches/groups/group-000675-02e451522ca9_research.md`

## `sources/bpf-next/arch/alpha/boot/misc.c`
- Purpose: boot-stage gzip decompression support adapted from old gzip/inflate code.
- Important symbols/config: boot-local I/O hooks (`puts` -> `srm_printk`), `fill_inbuf`, `flush_window`, `error`, `decompress_kernel`, `WSIZE`, `HEAP_SIZE`, `free_mem_ptr`, `free_mem_end_ptr`.
- Dependencies: textually includes `../../../lib/inflate.c`; uses boot allocator expectations from that code and boot-stage `malloc`, plus SRM console output.
- Integration role: provides the decompression engine used by `bootpz.c` to inflate the compressed kernel before final relocation.
- Risks: hard-coded temporary memory sizing (`0x200000`) is called out as FIXME; allocator/input/output globals make this single-shot and stateful. Any unexpected decompressor memory need can corrupt adjacent boot data.
- Study notes: because `inflate.c` is included directly, symbol names and expected helper functions in this file are part of the decompressor ABI.
