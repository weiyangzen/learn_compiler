# Research: sources/bpf-next/drivers/net/wireless/ti/wlcore/cmd.h

Source group: `group-002916-c491d8aaa3aa`
Grouped report: `Docs/researches/groups/group-002916-c491d8aaa3aa_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wlcore/cmd.h`
- Purpose: public command API and firmware command ABI definitions for wlcore. This header defines both callable helpers and the packed wire-format structs/enums sent to firmware.
- Important symbols: `enum wl1271_commands` maps numeric firmware opcodes; `enum cmd_templ` names template slots; `CMD_STATUS_*` enumerates firmware return codes; `WL1271_COMMAND_TIMEOUT` and `WL1271_EVENT_TIMEOUT` set command/event wait bounds.
- ABI details: nearly every firmware-facing struct is `__packed` and little-endian annotated (`__le16`, `__le32`), including `wl1271_cmd_header`, role start/stop, template set, key install, peer add/remove, fwlog config, DFS config, and test/calibration records.
- Integration role: consumers across init, scan, PS, AP/STA role management, and debugfs call the declared helpers here; this file is effectively the shared contract between feature code and `cmd.c`.
- Dependencies: relies on `wlcore.h` for core driver structs/types and Linux wireless headers via included types embedded in structs/macros; several values line up with constants consumed in `cmd.c` and `init.c`.
- Risks/study notes: command IDs and struct field ordering are firmware ABI, so typos or layout drift are high risk. The visible typo `CMD_STOP_CHANNEL_SWICTH` is stable ABI naming in code, so it must remain consistent unless all call sites and firmware expectations change.
