# Research: sources/bpf-next/drivers/pps/generators/sysfs.c

Source group: `group-003112-71a1b02a8778`
Grouped report: `Docs/researches/groups/group-003112-71a1b02a8778_research.md`

## `sources/bpf-next/drivers/pps/generators/sysfs.c`
Purpose: sysfs surface for PPS generators. Important symbols: `system_show`, `time_show`, `enable_store`, and exported `pps_gen_groups[]`. Dependencies/integration: calls back into generator driver methods via `pps_gen->info->get_time` and `enable`; attached by the generator core’s class. Risks/study notes: sysfs writes and ioctl `SETENABLE` both mutate `pps_gen->enabled`, so study both paths together when reasoning about state transitions.
