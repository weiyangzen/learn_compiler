# Research: sources/bpf-next/sound/soc/codecs/rt1316-sdw.h

Source group: `group-004304-856d44068a04`
Grouped report: `Docs/researches/groups/group-004304-856d44068a04_research.md`

## `sources/bpf-next/sound/soc/codecs/rt1316-sdw.h`
- Purpose: SDCA entity/control definitions and private state for the RT1316 SDW driver.
- Important symbols/config: declares function number `FUNC_NUM_SMART_AMP`, entity IDs for power domains, feature units, bypass unit, and UDMPU cluster; sample-frequency, mute, bypass, and channel constants map directly into `SDW_SDCA_CTL()` addresses.
- Dependencies/integration: included by `rt1316-sdw.c` to build readable register tables, controls, DAPM power events, and stream configuration; `struct rt1316_sdw_priv` holds runtime PM/init state plus optional BQ parameter blob.
- Risks: the header exposes only minimal device-specific state, so most behavior is encoded as raw register/control constants in the `.c` file; `params` exists in the struct but is not meaningfully used in the visible code.
- Study notes: this file is mainly a naming layer over SDCA address construction; understanding entity/function IDs is necessary to read the DAPM and control code.
