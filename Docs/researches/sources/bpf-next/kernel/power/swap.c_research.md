# Research: sources/bpf-next/kernel/power/swap.c

Source group: `group-003924-ccb306337d43`
Grouped report: `Docs/researches/groups/group-003924-ccb306337d43_research.md`

## `sources/bpf-next/kernel/power/swap.c`
- Purpose: persistent storage backend for hibernation images on swap, including swap-map management, signature/header handling, async BIO I/O, compression/decompression, and CRC32 validation.
- Important symbols: `struct swsusp_header`, `alloc_swapdev_block()`, `free_all_swap_pages()`, `swsusp_write()`, `swsusp_read()`, `swsusp_check()`, `swsusp_unmark()`, `swsusp_header_flags`, `hibernate_compression_threads`, `hib_comp_algo`.
- Dependencies: block layer/BIOs, swap allocator APIs, `snapshot_read_next()` / `snapshot_write_next()`, async crypto acomp, kernel threads, CRC32, and `power_kobj` for sysfs registration.
- Configuration and interfaces: image flags encode platform mode, compression mode, CRC32, hardware signature, and LZ4-vs-default compression; sysfs `hibernate_compression_threads`; boot param `hibernate_compression_threads=`.
- Integration role: on-disk image transport. It turns the in-memory snapshot stream into swap pages and reconstructs it on resume, while preserving enough metadata for `hibernate.c` to pick the right restore mode.
- Risks and study notes: correctness hinges on swap signature swapping (`HIBERNATE_SIG` vs original swap sig), extent tracking, and exact header flags; compression paths are multi-threaded and memory-hungry; read path does CRC only for compressed mode here because `SF_CRC32_MODE` is tied to compression in current writer logic.
