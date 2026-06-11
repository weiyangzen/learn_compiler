# Research: sources/bpf-next/sound/core/rawmidi_compat.c

Source group: `group-004210-741ae5838289`
Grouped report: `Docs/researches/groups/group-004210-741ae5838289_research.md`

## `sources/bpf-next/sound/core/rawmidi_compat.c`
- Purpose: compat ioctl shim for 32-bit userspace against the RawMIDI API, included directly into `rawmidi.c`.
- Important symbols: packed `snd_rawmidi_params32`, packed compat `compat_snd_rawmidi_status64`, helpers `snd_rawmidi_ioctl_params_compat()` and `snd_rawmidi_ioctl_status_compat64()`, dispatch entry `snd_rawmidi_ioctl_compat()`.
- ABI role: translates 32-bit field layouts into native `snd_rawmidi_params` / `snd_rawmidi_status64`; reuses native handlers for commands whose layout is already safe.
- Dependencies/integration: relies on `snd_rawmidi_output_params`, `snd_rawmidi_input_params`, `snd_rawmidi_output_status`, `snd_rawmidi_input_status`, and the main `snd_rawmidi_ioctl`.
- Risks: `avail`/`xruns` in compat status64 are truncated to `u32`, so large native counters are narrowed by design. This file assumes inclusion context from `rawmidi.c` for shared types and helpers.
- Study notes: same ioctl number `0x20` is multiplexed by payload type; compat dispatch distinguishes them with separate enum aliases.
