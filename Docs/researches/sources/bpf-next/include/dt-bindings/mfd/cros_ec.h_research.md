# Research: sources/bpf-next/include/dt-bindings/mfd/cros_ec.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/mfd/cros_ec.h`
Purpose: typed PWM channel identifiers for Chromium OS EC bindings. Important symbols: `CROS_EC_PWM_DT_KB_LIGHT`, `...DISPLAY_LIGHT`, and `...COUNT`. Dependencies/integration: lets DT refer to logical EC-managed PWM channels instead of board-specific raw numbering. Risks/study notes: channel count is explicit, so new logical classes require coordinated header and driver updates.
