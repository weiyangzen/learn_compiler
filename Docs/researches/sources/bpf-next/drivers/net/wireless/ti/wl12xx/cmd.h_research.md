# Research: sources/bpf-next/drivers/net/wireless/ti/wl12xx/cmd.h

Source group: `group-002914-e5ef7440be21`
Grouped report: `Docs/researches/groups/group-002914-e5ef7440be21_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl12xx/cmd.h`
- Purpose: command IDs and packed command payload definitions for wl12xx-specific test/config commands.
- Important symbols/config: defines `TEST_CMD_INI_FILE_*` IDs and command structs for general params, radio params, extended RF params, and channel switch.
- Dependencies/integration: included by `cmd.c` and `main.c`; fields embed wlcore headers plus wl12xx config structures.
- Risks/study notes: these are firmware ABI payloads, so size/packing/alignment are critical. Some structs include explicit padding fields to stabilize layout.
