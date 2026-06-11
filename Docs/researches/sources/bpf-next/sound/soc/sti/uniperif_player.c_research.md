# Research: sources/bpf-next/sound/soc/sti/uniperif_player.c

Source group: `group-004394-b026913457d1`
Grouped report: `Docs/researches/groups/group-004394-b026913457d1_research.md`

## `sources/bpf-next/sound/soc/sti/uniperif_player.c`
- Purpose: playback engine implementation for STI uniperipheral PCM/TDM/IEC958 outputs. Key logic lives in the IRQ handler, clock adjustment path, `uni_player_prepare_*()` family, DAI ops, and init path that attaches controls and IRQs.
- Dependencies/integration: called from `sti_uniperif.c`; depends on `uniperif.h`, syscon/regmap glue fields, a clock from DT, and ALSA controls for IEC958 status and oversampling adjustment.
- Risks/study notes: the trigger-limit validation uses `(!trigger_limit % 2)`, which is a precedence bug and does not test evenness as intended; `player->snd_ctrls` is assigned from arrays of pointers (`snd_sti_iec_ctl` / `snd_sti_pcm_ctl`) but later treated like a contiguous `struct snd_kcontrol_new` array; the code keeps a single `substream` pointer and mixes IRQ and control updates around it, so concurrent behavior depends heavily on the surrounding ALSA serialization.
