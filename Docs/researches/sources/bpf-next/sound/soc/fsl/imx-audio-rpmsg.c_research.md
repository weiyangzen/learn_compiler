# Research: sources/bpf-next/sound/soc/fsl/imx-audio-rpmsg.c

Source group: `group-004355-a1fcb52cf25d`
Grouped report: `Docs/researches/groups/group-004355-a1fcb52cf25d_research.md`

## `sources/bpf-next/sound/soc/fsl/imx-audio-rpmsg.c`
- Purpose: RPMsg transport-side driver that binds audio RPMsg channels and spawns two platform devices: one for the PCM/RPMsg backend and one for the machine driver.
- Important symbols: `struct imx_audio_rpmsg`, `imx_audio_rpmsg_cb()` for incoming message dispatch, `imx_audio_rpmsg_probe()/remove()`, and RPMsg id table entries `rpmsg-audio-channel` / `rpmsg-micfil-channel`.
- Dependencies/integration: depends on `imx-pcm-rpmsg.h` message structures and `platform_device_register_data()` to bridge from RPMsg to ASoC platform drivers.
- Risks/study notes: callback assumes `platform_get_drvdata(rpmsg_pdev)` is ready once `rpmsg_pdev` exists; errors during one platform-device registration do not unwind the other. Period notifications update shared state under per-direction spinlocks and then invoke stored callbacks.
