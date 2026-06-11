# Research: sources/bpf-next/sound/firewire/bebob/bebob_focusrite.c

Source group: `group-004215-012c50a8b335`
Grouped report: `Docs/researches/groups/group-004215-012c50a8b335_research.md`

## `sources/bpf-next/sound/firewire/bebob/bebob_focusrite.c`
Purpose: Focusrite Saffire/Saffire Pro model hooks for clock, rate, and metering behavior.

Important symbols/configuration: Saffire register offsets, `rates[]` lookup, `saffirepro_both_clk_freq_{get,set}()`, `saffirepro_both_clk_src_get()`, `saffire_meter_get()`, and exported specs such as `saffirepro_26_spec`, `saffire_le_spec`, `saffire_spec`. Dependencies/integration: plugged into `snd_bebob_spec` from probe-time ID matching; uses direct FireWire reads/writes, not generic BeBoB AV/C rate control for all models. Risks/study notes: clock-source mapping depends on comparing `spec->clock->types` pointer identity; meter channel reorder logic for Saffire LE is ad hoc and easy to regress.
