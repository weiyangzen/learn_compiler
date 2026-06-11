# Research: sources/bpf-next/sound/core/jack.c

Source group: `group-004207-0fe6e008c964`
Grouped report: `Docs/researches/groups/group-004207-0fe6e008c964_research.md`

## `sources/bpf-next/sound/core/jack.c`
- Purpose: higher-level jack abstraction combining ALSA kcontrols, optional input-device reporting, snd_device lifecycle, and optional debugfs event injection.
- Important symbols: `struct snd_jack`, internal `struct snd_jack_kctl`, constructors `snd_jack_new()` / `snd_jack_add_new_kctl()`, reporters `snd_jack_report()` and `snd_jack_set_key()`.
- Integration: uses `ctljack.c` helpers to build kcontrols, optionally allocates/registers an input device for switch/key events, and registers itself as `SNDRV_DEV_JACK`.
- Debug/config: `CONFIG_SND_JACK_INPUT_DEV` enables input reporting; `CONFIG_SND_JACK_INJECTION_DEBUG` adds per-jack debugfs knobs (`sw_inject_enable`, `jackin_inject`, status/mask/type views).
- Risks: debug injection can suppress normal hardware reporting for masked bits while enabled; list ownership is split between jack and kcontrol private free callbacks. Registration order matters because `snd_jack_set_key()` warns if called after input device registration.
- Study notes: `snd_jack_report()` caches hardware state, fans out to all associated kcontrols with their individual mask bits, then reports the remaining bits to the input subsystem.
