# Research: sources/bpf-next/drivers/soc/qcom/rpm_master_stats.c

Source group: `group-003292-1fbd472e4e92`
Grouped report: `Docs/researches/groups/group-003292-1fbd472e4e92_research.md`

## `sources/bpf-next/drivers/soc/qcom/rpm_master_stats.c`
- Purpose: debugfs reader for RPM “Master Stats v2” records, one file per named MSG RAM slice.
- Important symbols/configuration: `struct rpm_master_stats` is packed and mirrors firmware layout. DT requires parallel `qcom,master-names` strings and `qcom,rpm-msg-ram` phandles.
- Dependencies: debugfs/seq_file, OF address translation, direct MMIO mapping of shared MSG RAM.
- Integration role: manual-load diagnostics module exposing power transition counters/timestamps for RPM masters.
- Risks: debugfs is the only function, so probe intentionally fails on debugfs creation errors. Layout is fixed and unversioned in this file; mismatched firmware layout would print garbage.
- Study notes: resource mapping intentionally avoids platform-resource helpers because the memory is shared, referenced by phandle, and not necessarily owned solely by this device.
