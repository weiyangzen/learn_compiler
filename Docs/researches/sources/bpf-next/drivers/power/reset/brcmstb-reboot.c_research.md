# Research: sources/bpf-next/drivers/power/reset/brcmstb-reboot.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/brcmstb-reboot.c`
Purpose: Broadcom STB restart handler with per-process-node bit layouts.

Important symbols/config: DT match data picks `reset_bits_40nm` or `reset_bits_65nm`; probe gets a syscon regmap plus two register offsets from phandle args; handler writes `rst_src_en`, reads it back, writes `sw_mstr_rst`, then reads back again.

Dependencies/integration: syscon phandle-args lookup and restart sys_off registration.

Risks/study notes: globals (`regmap`, `rst_src_en`, `sw_mstr_rst`, `reset_masks`) make it effectively singleton; readbacks only detect bus errors, not semantic success.
