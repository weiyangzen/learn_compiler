# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/ps.h

Source group: `group-002917-42a1a3b34578`
Grouped report: `Docs/researches/groups/group-002917-42a1a3b34578_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/ps.h`
- Purpose: small public header for wlcore PS support.
- Important symbols/configuration: exports `wl1271_ps_set_mode()`, `wl12xx_ps_link_start()`, `wl12xx_ps_link_end()`, and timeout constant `WL1271_PS_COMPLETE_TIMEOUT`.
- Dependencies: includes `wlcore.h` and `acx.h`, so callers get core types plus PS-mode enum definitions.
- Integration role: shared contract between core logic and PS implementation.
- Risks: minimal; only notable point is that timeout constant is policy carried in a header.
- Study notes: this header defines no private state, only entry points and one timeout macro.
