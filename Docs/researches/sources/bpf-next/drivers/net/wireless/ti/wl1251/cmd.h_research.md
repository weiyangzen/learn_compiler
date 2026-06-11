# Research: sources/bpf-next/drivers/net/wireless/ti/wl1251/cmd.h

Source group: `group-002913-0c8f9895a9ef`
Grouped report: `Docs/researches/groups/group-002913-0c8f9895a9ef_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl1251/cmd.h`
Purpose: command protocol definitions for wl1251 mailbox commands, command headers/status codes, and request payload layouts.

Important symbols/configuration: `enum wl1251_commands` lists firmware command IDs; `struct wl1251_cmd_header` is the common mailbox header; structs define payloads for scan, join, path enable/disable, packet templates, VBM/TIM updates, PS mode, trigger-scan timeout, memory read/write, and key programming; constants include `WL1251_COMMAND_TIMEOUT`, scan options/durations, command status codes, and key/action types.

Dependencies: `wl1251.h`, cfg80211/mac80211 channel and SSID types.

Integration role: provides the ABI contract used by `cmd.c` and higher layers that need to prepare firmware commands.

Risks: all packed layouts are firmware-facing; several commands encode legacy/obsolete fields that still must be filled correctly; scan/join/key structures mix host endianness and little-endian fields, so callers must be precise.

Study notes: the most important runtime structs are `cmd_join`, `wl1251_cmd_scan`, `wl1251_cmd_ps_params`, and `wl1251_cmd_set_keys`.
