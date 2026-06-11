# Research: sources/bpf-next/drivers/power/reset/linkstation-poweroff.c

Source group: `group-003099-cc195153bada`
Grouped report: `Docs/researches/groups/group-003099-cc195153bada_research.md`

## `sources/bpf-next/drivers/power/reset/linkstation-poweroff.c`
Purpose: Buffalo LinkStation / Netgear ReadyNAS power-off and restart shim built on Marvell PHY register hacks.

Important symbols/config: board match data selects MDIO node name and PHY programming style; reboot notifier forces the restart state, while `linkstation_poweroff()` clears that and then calls `kernel_restart("Power off")` so restart logic drives the PHY to power down.

Dependencies/integration: PHY page-selection helpers, MDIO bus lookup, global `pm_power_off`, reboot notifier.

Risks/study notes: very board-specific and depends on the first PHY on a named bus; there is a visible lifetime bug: the matched node is released with `of_node_put(dn)` before `of_match_node(ls_poweroff_of_match, dn)` is used.
