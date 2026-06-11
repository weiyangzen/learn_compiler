# Research: sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_demod.h

Source group: `group-002234-dc628488f2dc`
Grouped report: `Docs/researches/groups/group-002234-dc628488f2dc_research.md`

## `sources/bpf-next/drivers/media/test-drivers/vidtv/vidtv_demod.h`
- Purpose: defines demod config/state and the CNR-threshold mapping structure.
- Key symbols: `struct vidtv_demod_cnr_to_qual_s`, `struct vidtv_demod_config`, `struct vidtv_demod_state`.
- Integration/risk/study notes: the state holds both DVB frontend object and simulated lock/SNR state; bridge code fills the config before probing the demod module.
