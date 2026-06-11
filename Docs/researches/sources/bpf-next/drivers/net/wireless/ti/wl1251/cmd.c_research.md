# Research: sources/bpf-next/drivers/net/wireless/ti/wl1251/cmd.c

Source group: `group-002913-0c8f9895a9ef`
Grouped report: `Docs/researches/groups/group-002913-0c8f9895a9ef_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/cmd.c`
Purpose: wl1251 command mailbox transport and implementations of higher-level firmware commands such as interrogate/configure, join, scan, power-save, templates, and VBM updates.

Important symbols/configuration: `wl1251_cmd_send()` writes a command buffer to `cmd_box_addr`, triggers firmware, polls for `WL1251_ACX_INTR_CMD_COMPLETE`, and enforces `WL1251_COMMAND_TIMEOUT`; `wl1251_cmd_interrogate()` and `wl1251_cmd_configure()` wrap ACX reads/writes; specialized helpers construct specific command structs (`wl1251_cmd_join`, `wl1251_cmd_scan`, `wl1251_cmd_ps_mode`, `wl1251_cmd_template_set`, `wl1251_cmd_trigger_scan_to`).

Dependencies: mailbox/register/memory IO, ACX definitions, power-save code, cfg80211 channel types, and `wl1251.h` runtime state.

Integration role: this is the synchronous firmware command path used by ACX config, scan/join control, template programming, and datapath enable/disable operations.

Risks: polling-based completion can stall for up to command timeout; commands assume DMA-safe buffers and 4-byte alignment; some fields use reversed BSSID layout or firmware-specific quirks; error checking varies by command, with some commands only validating transport completion and not detailed status.

Study notes: understand `wl1251_cmd_send()` first. Most other functions are message builders around it. Compare `cmd_scan` and `cmd_join` for how runtime driver state is encoded into firmware requests.
