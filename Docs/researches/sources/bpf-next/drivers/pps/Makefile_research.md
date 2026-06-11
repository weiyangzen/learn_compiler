# Research: sources/bpf-next/drivers/pps/Makefile

Source group: `group-003112-71a1b02a8778`
Grouped report: `Docs/researches/groups/group-003112-71a1b02a8778_research.md`

## `sources/bpf-next/drivers/pps/Makefile`
Purpose: builds the PPS core and subdirectories. Important configuration: `pps_core-y := pps.o kapi.o sysfs.o`, optional `kc.o` under `CONFIG_NTP_PPS`, `obj-y += clients/`, and generators only when `CONFIG_PPS_GENERATOR` is enabled. Integration/risk/study notes: `ccflags-$(CONFIG_PPS_DEBUG) := -DDEBUG` affects all PPS compilation units, so many `dev_dbg/pr_debug` paths become materially more useful during trace/debug work.
