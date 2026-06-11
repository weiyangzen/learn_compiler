# Research: sources/bpf-next/drivers/media/platform/verisilicon/hantro_vp9.h

Source group: `group-002225-43420148b38e`
Grouped report: `Docs/researches/groups/group-002225-43420148b38e_research.md`

## `sources/bpf-next/drivers/media/platform/verisilicon/hantro_vp9.h`
- Purpose: binary-layout header for VP9 probability/count data exchanged with Hantro G2 hardware and software probability update logic.
- Important symbols: `struct hantro_g2_mv_probs`, `struct hantro_g2_probs`, `struct hantro_g2_all_probs`, `struct mv_counts`, `struct symbol_counts`.
- Configuration/state: these structs encode tightly packed probability tables and symbol count arrays, including transform-size-specific coefficient buckets (`count_coeffs*`) and motion-vector statistics.
- Dependencies: none beyond basic integer types from included translation units.
- Integration role: shared contract between `hantro_vp9.c` allocation code and hardware/backend code that reads or writes these buffers.
- Risks: these are layout-sensitive definitions with no explicit packing annotations shown; any field reorder or type-size drift would break DMA/shared-memory ABI.
- Study notes: `struct symbol_counts` is the source object behind the pointer aliasing in `init_v4l2_vp9_count_tbl()`.
