# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_dec.c

Source group: `group-002213-198976c40c40`
Grouped report: `Docs/researches/groups/group-002213-198976c40c40_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_dec.c`
- Purpose: decoder-facing V4L2/vb2 implementation: format tables, ioctls, controls, queue setup, buffer lifecycle, and default decoder context initialization.
- Important symbols: `formats[]` capability table, `controls[]`, readiness check `s5p_mfc_ctx_ready`, ioctl handlers (`vidioc_*`), vb2 ops (`s5p_mfc_dec_qops`), control callbacks, and `s5p_mfc_dec_init`.
- Dependencies/integration: depends on common driver state, hardware ops for DPB sizing/cropping/flush, vb2 DMA-contig, and V4L2 event/control frameworks; core IRQ code advances the same context state machine this file prepares.
- Risks/study notes: format exposure is version-gated through `versions` bitmasks and must stay consistent with command-path codec support. Queue/state transitions are strict; many operations are only legal in narrow instance states like `MFCINST_INIT` or `MFCINST_HEAD_PARSED`.
