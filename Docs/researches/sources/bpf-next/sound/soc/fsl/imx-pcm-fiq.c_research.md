# Research: sources/bpf-next/sound/soc/fsl/imx-pcm-fiq.c

Source group: `group-004355-a1fcb52cf25d`
Grouped report: `Docs/researches/groups/group-004355-a1fcb52cf25d_research.md`

## `sources/bpf-next/sound/soc/fsl/imx-pcm-fiq.c`
- Purpose: alternative PCM backend using FIQ plus an hrtimer instead of DMAengine, tightly coupled to the i.MX SSI FIQ handler ABI.
- Important symbols: `struct imx_pcm_runtime_data`, `snd_hrtimer_callback()`, `snd_imx_pcm_prepare()/trigger()/pointer()`, `snd_imx_pcm_new()`, and exported `imx_pcm_fiq_init()/exit()`.
- Dependencies/integration: depends on ARM FIQ APIs, globals from `imx-ssi.h`/SSI FIQ assembly (`imx_ssi_fiq_*` symbols), and `imx-pcm.h` buffer-size constants.
- Risks/study notes: comments explicitly say `IMX_SSI_DMABUF_SIZE` must not change because the FIQ handler depends on it. This path uses raw FIQ register conventions (`ARM_r8`, `ARM_r9`) and global IRQ/FIQ state, so it is architecture- and implementation-sensitive.
