# Research: sources/bpf-next/drivers/s390/cio/fcx.c

Source group: `group-003157-0c319a85ad7c`
Grouped report: `Docs/researches/groups/group-003157-0c319a85ad7c_research.md`

## `sources/bpf-next/drivers/s390/cio/fcx.c`
- Purpose: helper library for constructing finalized FCX/transport-mode control blocks (`tcw`, `tccb`, `tsb`, `tidaw`, `dcw`).
- Important symbols: `tcw_init/finalize`, `tcw_set_*`, `tccb_init`, `tccb_add_dcw`, `tcw_add_tidaw`, getters like `tcw_get_tccb`/`tcw_get_tsb`.
- Dependencies: relies on FCX ABI structs from `<asm/fcx.h>` and DMA address conversion helpers.
- Integration role: low-level builder utilities consumed by transport-mode users and by the higher-level incremental builder in `itcw.c`.
- Risks: `tcw_finalize()` assumes contiguous non-TTIC TIDAW lists; count calculation is architecture-specific, especially `calc_cbc_size()` and `tccbl` packing.
- Study notes: read alongside `itcw.c`; `fcx.c` is the primitive layer, `itcw.c` is the convenience wrapper.
