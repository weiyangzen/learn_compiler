# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_dec.h

Source group: `group-002213-198976c40c40`
Grouped report: `Docs/researches/groups/group-002213-198976c40c40_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_dec.h`
- Purpose: decoder-side public declarations for codec ops, queue ops, ioctl ops, controls, and init helper.
- Important symbols: `get_dec_codec_ops`, `get_dec_queue_ops`, `get_dec_v4l2_ioctl_ops`, `s5p_mfc_dec_ctrls_setup/delete`, `s5p_mfc_dec_init`.
- Dependencies/integration: consumed by `s5p_mfc.c` when wiring up decoder contexts and the decoder video node.
- Risks/study notes: thin interface header; the main value is showing which decoder entrypoints the core driver relies on.
