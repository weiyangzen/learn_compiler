# Research: sources/bpf-next/sound/core/sound.c

Source group: `group-004211-55e3e133a505`
Grouped report: `Docs/researches/groups/group-004211-55e3e133a505_research.md`

## `sources/bpf-next/sound/core/sound.c`
- Purpose: ALSA core character-device/minor registry for non-OSS device files, plus module autoload and top-level `/dev/snd/*` open path.
- Important symbols/configuration: module params `major` and `cards_limit`; globals `snd_major`, `snd_ecards_limit`; `snd_request_card()`, `snd_lookup_minor_data()`, `snd_register_device()`, `snd_unregister_device()`, `snd_open()`, `snd_find_free_minor()`.
- Dependencies: Linux char-device registration, ALSA card/info/control/minor infrastructure, optional module autoload for `snd-card-*`, `snd-seq`, and `snd-timer`.
- Integration role: central registry mapping minors to ALSA device types and private data, installing device nodes and replacing `file_operations` on open with the registered subsystem handler.
- Risks/study notes: `snd_lookup_minor_data()` takes a device reference on the associated card, so callers must unref later; autoload temporarily drops `sound_mutex` and rechecks state after module load; dynamic-minor and static-minor builds differ materially in allocation policy.
