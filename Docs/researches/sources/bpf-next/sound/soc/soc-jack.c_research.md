# Research: sources/bpf-next/sound/soc/soc-jack.c

Source group: `group-004386-d18027f8b087`
Grouped report: `Docs/researches/groups/group-004386-d18027f8b087_research.md`

## `sources/bpf-next/sound/soc/soc-jack.c`
- Purpose: ASoC jack state management, including status reporting, DAPM pin synchronization, notifier dispatch, voltage-zone classification, and optional GPIO-backed detection.
- Important symbols/config:
  - `snd_soc_jack_report()` is the central state update path: updates `jack->status`, toggles associated DAPM pins, notifies listeners, syncs DAPM, then reports to core jack code.
  - `snd_soc_jack_add_zones()` / `snd_soc_jack_get_type()` support headset type detection from mic-bias voltage ranges.
  - `snd_soc_jack_add_pins()` binds logical jack bits to DAPM pins and creates matching controls.
  - Under `CONFIG_GPIOLIB`, `snd_soc_jack_add_gpios()` sets up descriptors, IRQs, delayed debounce work, PM notifier, and optional sysfs export.
- Dependencies:
  - ALSA jack/core SoC APIs, DAPM, GPIO descriptor consumer APIs, IRQ framework, PM notifier chain, workqueues, and tracepoints in `trace/events/asoc.h`.
- Integration role:
  - Lets machine drivers model physical jack insertion/removal and propagate the result into power routing, userspace jack state, and board-specific listeners.
  - GPIO helper path is a reusable canned implementation for simple mechanical/electrical detect lines.
- Risks:
  - `snd_soc_jack_report()` must sleep; callers from atomic/IRQ context need deferred work.
  - `jack_status_check` overrides GPIO-derived `report`, so board callbacks can silently replace raw GPIO semantics.
  - PM notifier registration errors are ignored; wake handling and resume rescan behavior may partially degrade.
  - `snd_soc_jack_free_gpios()` destroys one devres record for the device, which assumes one matching allocation pattern.
- Study notes:
  - The ordering in `snd_soc_jack_report()` matters: notifier runs before `snd_soc_dapm_sync()` to allow micbias-dependent logic.
  - GPIO path uses delayed work after IRQ and after resume/hibernate restore, avoiding racey direct reads.
