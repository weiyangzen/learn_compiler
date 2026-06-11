# Research: sources/bpf-next/drivers/s390/cio/itcw.c

Source group: `group-003157-0c319a85ad7c`
Grouped report: `Docs/researches/groups/group-003157-0c319a85ad7c_research.md`

## `sources/bpf-next/drivers/s390/cio/itcw.c`
- Purpose: incremental builder for FCX transport command blocks stored inside one caller-supplied contiguous buffer.
- Important symbols: `struct itcw`, `itcw_calc_size`, `itcw_init`, `itcw_add_dcw`, `itcw_add_tidaw`, `itcw_set_data`, `itcw_finalize`.
- Dependencies: FCX structs/helpers from `<asm/fcx.h>` and `fcx.c` APIs like `tcw_init`, `tccb_add_dcw`, `tcw_finalize`.
- Integration role: convenience layer that handles alignment, 4K-boundary issues, optional interrogate TCW creation, and TTIC insertion.
- Risks: buffer must sit below the 2G physical limit; restrictions are explicit in comments. `itcw_add_tidaw()` silently inserts TTICs when crossing a page boundary, so maximum TIDAW counts must include that overhead.
- Study notes: `fit_chunk()` is the allocator core; it enforces both alignment and “must not cross 4K” constraints for selected chunks.
