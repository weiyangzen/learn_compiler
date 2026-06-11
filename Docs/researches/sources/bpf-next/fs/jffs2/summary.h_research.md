# Research: sources/bpf-next/fs/jffs2/summary.h

Source group: `group-003598-08c7815d2328`
Grouped report: `Docs/researches/groups/group-003598-08c7815d2328_research.md`

## `sources/bpf-next/fs/jffs2/summary.h`
- Purpose: define summary feature ABI, in-memory/on-flash record layouts, block-state enums, and compile-time stubs when summary support is disabled.
- Important symbols: `MAX_SUMMARY_SIZE`, `BLK_STATE_*`, `JFFS2_SUMMARY_NOSUM_SIZE`, `struct jffs2_sum_*_flash`, `struct jffs2_sum_*_mem`, `struct jffs2_summary`, `JFFS2_SUMMARY_FRAME_SIZE`, `jffs2_sum_active()`.
- Key configuration: entire API switches under `CONFIG_JFFS2_SUMMARY`; disabled mode compiles callers against no-op macros.
- Dependencies: Linux `uio.h`, `linux/jffs2.h`, and all callers in `scan.c`, `summary.c`, `nodemgmt.c`, `writev.c`, `wbuf.c`.
- Integration role: this header is the contract for summary record encoding and the compile-time feature gate used throughout the subsystem.
- Risks: structs are `packed` and part of on-flash format, so field order/size changes are ABI-breaking; note minor visible typos in comments and identifiers, which are harmless unless mirrored elsewhere.
- Study notes: memorize the size macros and the difference between flash-form summary entries and the linked-list memory forms used during collection.
