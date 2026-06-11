# Research: sources/bpf-next/drivers/media/radio/radio-sf16fmr2.c

Source group: `group-002228-0fa54fcdd270`
Grouped report: `Docs/researches/groups/group-002228-0fa54fcdd270_research.md`

## `sources/bpf-next/drivers/media/radio/radio-sf16fmr2.c`
- Purpose: ISA/PnP driver for SF16-FMR2/FMD2 cards, using the generic `snd_tea575x` helper and optional external volume/balance hardware.
- Key symbols/config: `fmr2_tea_ops` maps TEA575x pin access to raw I/O, `tc9154a_set_attenuation()` drives the optional PT2254A/TC9154A-like volume chip, `fmr2_tea_ext_init()` conditionally adds `V4L2_CID_AUDIO_VOLUME` and `V4L2_CID_AUDIO_BALANCE`.
- Dependencies/integration: integrates with `media/drv-intf/tea575x.h`, ISA and PnP registration, V4L2 controls, and per-card `snd_tea575x_init()/exit()`.
- Risks/study notes: mixed ISA/PnP detection with global card arrays; `snd_tea575x_init()` failure path in `fmr2_probe()` releases I/O space but does not visibly unregister the already-registered `v4l2_device`; most card behavior is inherited from the shared TEA575x layer, so this file is mainly board wiring.
