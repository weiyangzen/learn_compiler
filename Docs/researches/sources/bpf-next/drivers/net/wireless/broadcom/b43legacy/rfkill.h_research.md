# Research: sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/rfkill.h

Source group: `group-002782-c78b98d5e63a`
Grouped report: `Docs/researches/groups/group-002782-c78b98d5e63a_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/b43legacy/rfkill.h`
- Purpose: rfkill polling API surface.
- Important symbols: `b43legacy_rfkill_poll()` and `b43legacy_is_hw_radio_enabled()`.
- Dependencies/integration: consumed by whichever lifecycle code registers the rfkill polling hook; no local constants or config logic.
- Risks: none beyond the semantics inherited from `rfkill.c`.
- Study notes: mostly a thin declaration header.
