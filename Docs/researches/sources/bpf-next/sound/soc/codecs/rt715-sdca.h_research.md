# Research: sources/bpf-next/sound/soc/codecs/rt715-sdca.h

Source group: `group-004318-79007a7f543a`
Grouped report: `Docs/researches/groups/group-004318-79007a7f543a_research.md`

## `sources/bpf-next/sound/soc/codecs/rt715-sdca.h`
- Purpose: shared definitions for the RT715 SDCA codec path.
- Important symbols: `struct rt715_sdca_priv` holds both regmaps, slave pointer, PM/init flags, and per-control cached values; `struct rt715_sdca_kcontrol_private` carries `reg_base/count/max/shift/invert` for custom ALSA controls.
- Configuration surface: the header defines vendor NIDs, indexed-register offsets, SDCA function/entity/control/channel IDs, dB step size (`RT715_SDCA_DB_STEP`), and AIF IDs.
- Dependencies: used by both the SDCA codec implementation and its bus/transport-side initialization code.
- Integration role: it is the contract that ties SDCA control addressing (`SDW_SDCA_CTL`) to RT715-specific entity/control IDs.
- Risks: the constant set is dense and mixes vendor NID/index space with SDCA entity IDs, so caller confusion between `regmap` and `mbq_regmap` accesses is easy.
- Study notes: `hw_sdw_ver` is stored in the private struct, but visible code only records it during init; version-specific behavior currently happens through runtime register reads instead.
