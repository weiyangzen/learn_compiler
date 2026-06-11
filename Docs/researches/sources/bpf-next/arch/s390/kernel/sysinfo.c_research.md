# Research: sources/bpf-next/arch/s390/kernel/sysinfo.c

Source group: `group-000870-29e81e8cca0e`
Grouped report: `Docs/researches/groups/group-000870-29e81e8cca0e_research.md`

## `sources/bpf-next/arch/s390/kernel/sysinfo.c`
- Exposes machine, LPAR, VM, and topology information through `/proc/sysinfo`, debugfs STSI raw pages, and a service-level registration/printing interface.
- `stsi_1_1_1`, `stsi_1_2_2`, `stsi_2_2_2`, `stsi_3_2_2`, `stsi_15_1_x` decode different STSI levels, convert EBCDIC/UTF-8 names, and print fields with special handling for historical STSI quirks.
- Service-level subsystem keeps a global list under `service_level_sem`; `/proc/service_levels` sequences registered providers, with a built-in VM provider using `cpcmd("QUERY CPLEVEL")`.
- `s390_adjust_jiffies()` recalculates `loops_per_jiffy` from STSI CPU capability using kernel FPU helpers because capability encoding can be floating-point-like.
- Debugfs uses `STSI_FILE()` macros to expose raw STSI blocks by level and a symlink to the active topology level.
- Risks/study notes: many fields are firmware-defined and encoding-sensitive; capability handling is intentionally odd; proc/debugfs output depends on STSI availability and topology feature flags.
