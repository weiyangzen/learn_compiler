# Research: sources/bpf-next/sound/soc/codecs/rt722-sdca.h

Source group: `group-004318-79007a7f543a`
Grouped report: `Docs/researches/groups/group-004318-79007a7f543a_research.md`

## `sources/bpf-next/sound/soc/codecs/rt722-sdca.h`
- Purpose: RT722 SDCA shared state and hardware definitions.
- Important symbols: `struct rt722_sdca_priv` stores component/slave pointers, PM/init flags, interrupt/jack bookkeeping, DMIC/headset mute state, and `hw_vid`; `struct rt722_sdca_dmic_kctrl_priv` describes DMIC multichannel controls.
- Configuration surface: defines vendor NIDs, indexed register offsets, SDCA entities/controls/channels, sample-rate indices, function-status bit `FUNCTION_NEEDS_INITIALIZATION`, jack-source enum, and hardware-version enum.
- Dependencies: shared by the RT722 codec and SoundWire bus files.
- Integration role: acts as the register and state contract for all RT722 control, init, and interrupt logic.
- Risks: the constant set is large and version-sensitive; some IDs are subtle, such as `RT722_SDCA_ENT0` being used for function-status controls and `RT722_SDCA_CTL_ACTUAL_POWER_STATE` sharing numeric value `0x10` with function-status/sample-rate control IDs in other contexts.
- Study notes: public prototypes expose index helpers to the bus layer, and the header is where the driver’s version split (`RT722_VA` vs `RT722_VB`) becomes explicit.
