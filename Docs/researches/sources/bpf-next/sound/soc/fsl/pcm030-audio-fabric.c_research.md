# Research: sources/bpf-next/sound/soc/fsl/pcm030-audio-fabric.c

Source group: `group-004355-a1fcb52cf25d`
Grouped report: `Docs/researches/groups/group-004355-a1fcb52cf25d_research.md`

## `sources/bpf-next/sound/soc/fsl/pcm030-audio-fabric.c`
- Purpose: simple fabric/machine driver for the Phytec pcm030 board, connecting MPC5200 PSC AC97 DAIs to a WM9712 codec device.
- Important symbols: static DAI link definitions `analog` and `iec958`, global `pcm030_card`, `pcm030_fabric_probe()`, and remove path unregistering both card and spawned codec platform device.
- Dependencies/integration: depends on board compatibility `phytec,pcm030`, AC97 CPU DAI names from `mpc5200_psc_ac97.c`, and a DT phandle `asoc-platform`.
- Risks/study notes: it dynamically allocates/registers a `wm9712-codec` platform device and requests the module explicitly; this is older-style glue compared with DT-native codec discovery.
