# Research: sources/bpf-next/drivers/net/wireless/marvell/libertas/cmd.h

Source group: `group-002824-759851a63809`
Grouped report: `Docs/researches/groups/group-002824-759851a63809_research.md`

## `sources/bpf-next/drivers/net/wireless/marvell/libertas/cmd.h`
- Purpose: declarations and convenience macros for the Libertas command subsystem.
- Important symbols: `struct cmd_ctrl_node`, `lbs_cmd`/`lbs_cmd_with_response` macros, async/sync command APIs, PS/radio/regulatory/register helpers.
- Dependencies: `host.h`, `dev.h`, cfg80211 types.
- Integration role: command API boundary used by cfg80211, debugfs, ethtool, and likely bus/front-end code.
- Risks: `lbs_cmd` macro temporarily rewrites `cmd->hdr.size`, so callers must set the outbound size correctly before invocation.
