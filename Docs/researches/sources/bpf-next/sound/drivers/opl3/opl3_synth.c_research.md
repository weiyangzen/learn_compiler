# Research: sources/bpf-next/sound/drivers/opl3/opl3_synth.c

Source group: `group-004213-bc7b8128b857`
Grouped report: `Docs/researches/groups/group-004213-bc7b8128b857_research.md`

## `sources/bpf-next/sound/drivers/opl3/opl3_synth.c`
Purpose: hwdep/ioctl/write interface plus FM patch storage/lookup/reset logic for OPL chips.

Key symbols/config: `snd_opl3_ioctl()` supports direct FM ioctls (`INFO`, `RESET`, `PLAY_NOTE`, `SET_VOICE`, `SET_PARAMS`, `SET_MODE`, `SET_CONNECTION`, optionally `CLEAR_PATCHES`); patch management lives in `snd_opl3_load_patch()`, `snd_opl3_find_patch()`, `snd_opl3_clear_patches()`; register programming helpers are `snd_opl3_play_note()`, `snd_opl3_set_voice()`, `snd_opl3_set_params()`.

Dependencies: `sound/asound_fm.h` ABI structs, `opl3_voice.h`, optional sequencer support for patch loading.

Integration role: exposes a direct user/kernel control surface for FM programming and stores the patch library later consumed by `opl3_midi.c`.

Risks/study notes: patch hash key `(prog + bank) % OPL3_PATCH_HASH_SIZE` is intentionally simple and collision-heavy; no locking around patch-table mutation is visible here; direct register ioctls trust user-provided voice/parameter ranges except for local bounds checks.
