# Research: sources/bpf-next/sound/drivers/opl3/opl3_oss.c

Source group: `group-004213-bc7b8128b857`
Grouped report: `Docs/researches/groups/group-004213-bc7b8128b857_research.md`

## `sources/bpf-next/sound/drivers/opl3/opl3_oss.c`
Purpose: OSS sequencer emulation layer on top of the OPL3 sequencer/MIDI engine.

Key symbols/config: `oss_callback` for open/close/ioctl/load_patch/reset; `snd_opl3_oss_create_port()` allocates an ALSA sequencer port and MIDI channel set for OSS semantics; `snd_opl3_load_patch_seq_oss()` imports `struct sbi_instrument` patches into bank 127.

Dependencies: built only with `CONFIG_SND_SEQUENCER_OSS`; relies on sequencer APIs, `opl3_ops`, and patch-loading helpers from `opl3_synth.c`.

Integration role: optional companion to the normal ALSA sequencer port, providing OSS-compatible synth registration and patch upload/ioctl behavior.

Risks/study notes: `snd_opl3_init_seq_oss()` calls `snd_device_register()` only when `snd_opl3_oss_create_port(opl3)` returns nonzero, which looks inverted; OSS ioctl coverage is intentionally narrow and rejects obsolete operations rather than emulating them.
