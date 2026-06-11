# Research: sources/bpf-next/drivers/pps/clients/pps-ldisc.c

Source group: `group-003112-71a1b02a8778`
Grouped report: `Docs/researches/groups/group-003112-71a1b02a8778_research.md`

## `sources/bpf-next/drivers/pps/clients/pps-ldisc.c`
Purpose: serial line-discipline PPS source using carrier-detect transitions on a TTY. Important symbols: `pps_tty_dcd_change()`, `pps_tty_open()/close()`, `pps_ldisc_ops`, and `pps_lookup_dev()` cookie binding. Dependencies/integration: layers on top of `N_TTY`, registers `N_PPS`, and uses the PPS core’s lookup-cookie escape hatch to map `tty_struct *` back to a `pps_device`. Risks/study notes: comments call out convoluted ldisc locking; lookup returning `NULL` is treated as unexpected but survivable; this is a good file to study the intended use of `pps_lookup_dev()`.
