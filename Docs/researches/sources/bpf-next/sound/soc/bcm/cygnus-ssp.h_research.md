# Research: sources/bpf-next/sound/soc/bcm/cygnus-ssp.h

Source group: `group-004268-a771cc51d1c8`
Grouped report: `Docs/researches/groups/group-004268-a771cc51d1c8_research.md`

## `sources/bpf-next/sound/soc/bcm/cygnus-ssp.h`
- Purpose: shared ABI/header for the Cygnus SSP and PCM halves; defines port counts, mode constants, ring-buffer register layouts, per-port state, and exported registration helpers.
- Key symbols/config: `struct ringbuf_regs`, `struct cygnus_ssp_regs`, `struct cygnus_aio_port`, `struct cygnus_audio`; `RINGBUF_REG_PLAYBACK()`/`RINGBUF_REG_CAPTURE()` synthesize register layouts from offset macros supplied by the C files.
- Integration/risks/study: consumed by both `cygnus-ssp.c` and `cygnus-pcm.c`; it is the contract that lets the CPU-DAI side stash runtime objects and the PCM side find MMIO/register assignments. Notable nits: duplicate `extern cygnus_ssp_set_custom_fsync_width()` declaration and the typo `CYGNUS_AUIDO_MAX_NUM_CLKS`.
