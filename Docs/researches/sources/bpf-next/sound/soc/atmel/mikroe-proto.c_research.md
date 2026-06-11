# Research: sources/bpf-next/sound/soc/atmel/mikroe-proto.c

Source group: `group-004267-0dc039a099ea`
Grouped report: `Docs/researches/groups/group-004267-0dc039a099ea_research.md`

## `sources/bpf-next/sound/soc/atmel/mikroe-proto.c`
- Purpose: small WM8731 machine driver for the MikroElektronika PROTO board.
- Important symbols: fixed board crystal `XTAL_RATE 12288000`; `snd_proto_init()` sets codec sysclk to `WM8731_SYSCLK_XTAL`; DAPM exposes “Microphone Jack” and “Headphone Jack”.
- Dependencies/integration: DT-driven card assembly from `model`, `audio-codec`, `i2s-controller`, and DAI format/clock-master properties; builds a single `snd_soc_dai_link` dynamically and registers via `devm_snd_soc_register_card`.
- Risks: global static `snd_proto` card means the driver is effectively single-instance; board routing is fixed to WM8731 analog pins and assumes a simple 1-link topology.
- Study notes: clock-provider parsing accepts either explicit phandles for bit/frame master or flag-style properties, but it requires both masters to resolve to the same endpoint.
