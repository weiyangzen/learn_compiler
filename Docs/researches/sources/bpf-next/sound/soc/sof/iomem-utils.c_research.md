# Research: sources/bpf-next/sound/soc/sof/iomem-utils.c

Source group: `group-004390-f74ee12a8072`
Grouped report: `Docs/researches/groups/group-004390-f74ee12a8072_research.md`

## `sources/bpf-next/sound/soc/sof/iomem-utils.c`
- Purpose: generic non-inlined MMIO, mailbox, and firmware block copy helpers used via `snd_sof_dsp_ops`.
- Important symbols: `sof_io_write/read/write64/read64`, `sof_mailbox_write/read`, `sof_block_write`, `sof_block_read`.
- Dependencies: standard Linux IO helpers, `snd_sof_dsp_get_bar_index()`, and device BAR mappings stored in `sdev->bar[]`.
- Integration role: shared transport primitives for many DSP implementations; platform ops tables point at these helpers instead of open-coding MMIO access.
- Risks: `sof_block_write()` handles tail bytes by read-modify-write of one 32-bit word and does an unaligned `*(u32 *)` read from source bytes; correct but ABI/arch assumptions deserve attention. BAR index lookup failure is surfaced directly.
- Study notes: `sof_block_write()` is the interesting piece; it preserves unaffected bytes when size is not 4-byte aligned.
