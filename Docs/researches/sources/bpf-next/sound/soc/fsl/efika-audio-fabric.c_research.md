# Research: sources/bpf-next/sound/soc/fsl/efika-audio-fabric.c

Source group: `group-004351-7abb84abb872`
Grouped report: `Docs/researches/groups/group-004351-7abb84abb872_research.md`

## `sources/bpf-next/sound/soc/fsl/efika-audio-fabric.c`
Purpose: Minimal machine/fabric driver for the Efika board using MPC5200 PSC AC97 controllers with the `stac9766` codec.

Important symbols/configuration: Defines two DAI links with `SND_SOC_DAILINK_DEFS`: one analog link (`mpc5200-psc-ac97.0` to `stac9766-hifi-analog`) and one IEC958 link (`mpc5200-psc-ac97.1` to `stac9766-hifi-IEC958`), both using platform `mpc5200-pcm-audio`. `card` is a static `snd_soc_card` named `"Efika"`.

Dependencies/integration: This is old-style board init code using `module_init`, `of_machine_is_compatible("bplan,efika")`, manual `platform_device_alloc("soc-audio", 1)`, `platform_set_drvdata(pdev, &card)`, and `platform_device_add()`. It relies on the legacy `soc-audio` platform model and matching AC97 CPU/platform/codec component names.

Risks: There is no remove path and device lifetime is tied to the manually allocated platform device. The code only probes on a hardcoded machine compatibility and returns `0` after registering the fabricated platform device, so error handling is limited to allocation/add failures. This is legacy ASoC card registration style rather than modern devm/platform-driver patterns.

Study notes: The file contains no dynamic clocking, routing, or controls; its entire job is assembling named components into a two-link sound card on Efika hardware.
