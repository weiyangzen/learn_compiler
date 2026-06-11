# Research: sources/bpf-next/sound/soc/codecs/wcd-clsh-v2.h

Source group: `group-004327-427e5031a723`
Grouped report: `Docs/researches/groups/group-004327-427e5031a723_research.md`

## `sources/bpf-next/sound/soc/codecs/wcd-clsh-v2.h`
Purpose: public header for the Class-H controller API and its shared enums/bitmask states.

Important symbols/configuration:
- `enum wcd_clsh_event`: `WCD_CLSH_EVENT_PRE_DAC`, `WCD_CLSH_EVENT_POST_PA`.
- State bitmasks: `WCD_CLSH_STATE_EAR`, `HPHL`, `HPHR`, `LO`, `AUX`; `IDLE` is zero.
- Modes in `enum wcd_clsh_mode` distinguish Class-H variants, Class-AB variants, and `CLS_NONE`.
- `enum wcd_codec_version` gates old/new Class-H implementations.
- Public ABI uses opaque `struct wcd_clsh_ctrl *`.

Dependencies/integration:
- Includes `<sound/soc.h>` because the allocator takes `struct snd_soc_component *`.
- Consumed by codec drivers and the implementation file.

Risks:
- The state model is bitmask-based, but `wcd_clsh_ctrl_set_state()` in the C file stores a single `nstate`; multi-output coexistence must be handled carefully by callers.
- `WCD_CLSH_STATE_MAX` is `4` while `AUX` is `BIT(4)`; the separate `WCD_CLSH_V3_STATE_MAX` avoids obvious breakage, but the naming is easy to misread.

Study notes:
- Treat this header as the control-plane contract for power-state transitions.
- Version enum boundary at `WCD937X` is the important compatibility pivot.
