# Research: sources/bpf-next/drivers/staging/media/meson/vdec/vdec_hevc.c

Source group: `group-003340-05c19c960dd2`
Grouped report: `Docs/researches/groups/group-003340-05c19c960dd2_research.md`

## `sources/bpf-next/drivers/staging/media/meson/vdec/vdec_hevc.c`
Implements `amvdec_ops` for the Meson HEVC/VP9 decode block: firmware DMA load, stream-buffer setup, esparser routing, clock/power/isolation sequencing, and start/stop glue around per-codec `codec_ops`. Key dependencies are DOS/HEVC register helpers, AO power `regmap`, DMA-coherent firmware staging, and revision checks for `G12A`/`SM1` extra clocks and alternate power bits. Main risks are tight hardware ordering assumptions, polling without delay in firmware DMA completion, static firmware staging locals that look unnecessary/shared, and asymmetry in cleanup paths if later revisions change clock or power requirements.
