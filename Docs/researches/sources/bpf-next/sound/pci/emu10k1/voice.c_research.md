# Research: sources/bpf-next/sound/pci/emu10k1/voice.c

Source group: `group-004246-b5c4c083fe7d`
Grouped report: `Docs/researches/groups/group-004246-b5c4c083fe7d_research.md`

## `sources/bpf-next/sound/pci/emu10k1/voice.c`

- Purpose: voice allocator/free logic for EMU10K1 hardware channels.
- Important symbols:
  - `voice_alloc()` implements round-robin allocation starting from `emu->next_free_voice`, with even/odd alignment for multi-voice stereo groups.
  - `snd_emu10k1_voice_alloc()` allocates `channels` groups of `count` voices, optionally reclaiming synth voices through `emu->get_synth_voice`.
  - `voice_free()` and `snd_emu10k1_voice_free()` reset dirty voices via `snd_emu10k1_voice_init()` and clear ownership metadata.
- Dependencies/configuration:
  - Uses `voice_lock`, `NUM_G`, voice `use` types, and optional synth voice stealing callback.
- Integration role:
  - Shared allocator used by PCM and synth/DSP paths to reserve hardware voice slots safely.
- Risks:
  - Allocation failure unwinds partially allocated groups; callers must expect sparse failure behavior under pressure.
  - `last` flag drives multi-voice free iteration; corrupt grouping metadata would break cleanup.
- Study notes: simple but central; read before following playback/EFX voice setup in `emupcm.c`.
