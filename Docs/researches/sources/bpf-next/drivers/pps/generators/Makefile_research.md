# Research: sources/bpf-next/drivers/pps/generators/Makefile

Source group: `group-003112-71a1b02a8778`
Grouped report: `Docs/researches/groups/group-003112-71a1b02a8778_research.md`

## `sources/bpf-next/drivers/pps/generators/Makefile`
Purpose: builds PPS generator core plus optional generator drivers. Important configuration: `pps_gen_core-y := pps_gen.o sysfs.o`, optional `pps_gen-dummy.o` and `pps_gen_tio.o`, plus shared debug define. Integration/risk/study notes: generators have their own core and sysfs, parallel to but separate from `pps.o`/`sysfs.o`.
