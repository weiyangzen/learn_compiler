# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-g2d/g2d.h

Source group: `group-002212-580b42f2191d`
Grouped report: `Docs/researches/groups/group-002212-580b42f2191d_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-g2d/g2d.h`
- Purpose: shared internal types and prototypes for the G2D driver.
- Important symbols: `struct g2d_dev`, `struct g2d_ctx`, `struct g2d_frame`, `struct g2d_fmt`, `struct g2d_variant`, `TYPE_G2D_3X`, `TYPE_G2D_4X`.
- Dependencies/integration: used by `g2d.c` and `g2d-hw.c`; ties V4L2 m2m state to hardware state.
- Risks/study notes: `num_inst` exists but is not used in the visible code. The frame model stores crop size plus offsets and cached derived fields (`stride`, `bottom`, `right`, `size`), so format/selection changes must keep them consistent.
