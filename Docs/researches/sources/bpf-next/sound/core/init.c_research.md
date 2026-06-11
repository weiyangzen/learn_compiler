# Research: sources/bpf-next/sound/core/init.c

Source group: `group-004207-0fe6e008c964`
Grouped report: `Docs/researches/groups/group-004207-0fe6e008c964_research.md`

## `sources/bpf-next/sound/core/init.c`
- Purpose: central ALSA card lifecycle code: allocation, slot assignment, registration, disconnection, file tracking, power-wait helpers, sysfs attributes, and final free.
- Important symbols: `snd_card_new()`, `snd_devm_card_new()`, `snd_card_register()`, `snd_card_disconnect()`, `snd_card_free()`, `snd_card_file_add()/remove()`, `snd_power_ref_and_wait()`.
- Integration: owns global card tables `snd_cards[]` and `snd_cards_lock`, allocates `card_dev`, creates control and proc roots, registers all `snd_device`s, and exposes sysfs `id` / `number`.
- Hot-unplug model: open ALSA files are tracked in `card->files_list`; disconnect swaps their `f_op` to `snd_shutdown_f_ops`, wakes sleepers, disconnects devices, removes proc/debugfs/sysfs visibility, and waits for refs to drain before final free.
- Risks: slot selection depends on module `slots[]` policy and `snd_ecards_limit`; ID uniqueness is enforced under `snd_card_mutex`, with fallback generation from names. Correct refcounting on `card_dev` is critical because file tracking and delayed free both rely on it.
- Study notes: this file ties together most other core pieces; many subsystems register themselves as `snd_device`s so `snd_card_register()` / disconnect / free become the single ordering point.
