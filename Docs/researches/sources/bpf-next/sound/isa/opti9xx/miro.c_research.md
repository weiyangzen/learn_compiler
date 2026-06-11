# Research: sources/bpf-next/sound/isa/opti9xx/miro.c

Source group: `group-004230-f65226c342c4`
Grouped report: `Docs/researches/groups/group-004230-f65226c342c4_research.md`

## `sources/bpf-next/sound/isa/opti9xx/miro.c`
- Purpose: ALSA driver for miroSOUND PCM1 pro / PCM12 / PCM20 Radio cards, combining OPTi9xx controller setup with a proprietary ACI control interface for mixer/radio/equalizer features.
- Important symbols: ACI transport (`aci_busy_wait()`, `snd_aci_cmd()`), mixer callbacks (`snd_miro_get/put_*`), OPTi MC accessors (`snd_miro_read/write`), detection (`snd_card_miro_detect()`, `snd_card_miro_aci_detect()`), configuration (`snd_miro_configure()`), and ISA/PnP probes.
- Dependencies: ALSA WSS, MPU401, OPL4, control/proc/info APIs, `sound/aci.h`, ISA/PnP resource helpers.
- Integration role: configures the OPTi MC registers for codec/MPU resources, exposes extra ACI-backed controls unavailable in generic OPTi drivers, and publishes a proc page summarizing detected model/firmware/resource data.
- Risks: `aci_device` is global/static, so the ACI layer is effectively singleton-scoped. ACI command transport is timeout-heavy and sleeps in progressively longer intervals; failures propagate into many mixer operations. Hardware support is intentionally narrow (`82C924`/`82C929`).
- Study notes: the file layers two control planes: OPTi MC registers for codec routing and ACI commands for higher-level mixer/device functions.
