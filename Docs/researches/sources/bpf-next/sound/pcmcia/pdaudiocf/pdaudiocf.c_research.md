# Research: sources/bpf-next/sound/pcmcia/pdaudiocf/pdaudiocf.c

Source group: `group-004260-49cb49706735`
Grouped report: `Docs/researches/groups/group-004260-49cb49706735_research.md`

## `sources/bpf-next/sound/pcmcia/pdaudiocf/pdaudiocf.c`
- Purpose: PCMCIA attachment/configuration layer for the Sound Core PDAudioCF card.
- Important symbols/configuration: per-card module params `index[]`, `id[]`, `enable[]`; global `card_list[]` for slot tracking; lifecycle helpers `snd_pdacf_probe()`, `pdacf_config()`, `snd_pdacf_assign_resources()`, `snd_pdacf_detach()`, suspend/resume callbacks, and PCMCIA ID table.
- Dependencies: ALSA card/device APIs, PCMCIA resource/config APIs, threaded IRQ hooks `pdacf_interrupt`/`pdacf_threaded_irq`, and unseen helpers declared in `pdaudiocf.h` such as `snd_pdacf_create()`, `snd_pdacf_ak4117_create()`, and `snd_pdacf_pcm_new()`.
- Integration role: allocates the ALSA card and `snd_pdacf`, requests I/O and IRQ resources from the PCMCIA layer, enables the device, then delegates hardware bring-up and PCM/control creation to the PDAudioCF core code.
- Risks: resource ownership is split across PCMCIA, ALSA device destructors, and detach paths, so error unwinding is easy to get wrong; `card_list[]` and slot assignment are global and probe-order sensitive; `config_index` is set twice (`1` then `0x5`) as the flow narrows from generic setup to actual configuration.
- Study notes: treat this as the hotplug wrapper around the real device logic; the most important visible contract is `snd_pdacf_assign_resources()`, which marks the card configured, creates AK4117 state, builds PCM, and registers the card.
