# Research: sources/bpf-next/sound/core/sound_oss.c

Source group: `group-004211-55e3e133a505`
Grouped report: `Docs/researches/groups/group-004211-55e3e133a505_research.md`

## `sources/bpf-next/sound/core/sound_oss.c`
- Purpose: OSS compatibility minor registry layered on ALSA, including lookup, registration/unregistration, and `/proc` reporting for OSS-style device nodes.
- Important symbols: `snd_lookup_oss_minor_data()`, `snd_register_oss_device()`, `snd_unregister_oss_device()`, `snd_oss_kernel_minor()`, OSS minor arrays and alias handling (`audio`, `dmmidi`, etc.).
- Dependencies: ALSA core/minor structures, OSS sound registration helpers, procfs, and `linux/sound.h`.
- Integration role: maps ALSA card/device types onto OSS minor numbers and registers special OSS device nodes, sometimes with secondary alias minors for compatibility.
- Risks/study notes: registration can install a primary and secondary alias minor pointing to the same `snd_minor` record; unregister intentionally drops the mutex before `unregister_sound_special()` because that path may release cards and deadlock otherwise.
