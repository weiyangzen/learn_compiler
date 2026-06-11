# Research: sources/bpf-next/arch/mips/loongson2ef/lemote-2f/pm.c

Source group: `group-000792-f825c876a8c4`
Grouped report: `Docs/researches/groups/group-000792-f825c876a8c4_research.md`

## `sources/bpf-next/arch/mips/loongson2ef/lemote-2f/pm.c`
Purpose: suspend wakeup policy for 2F laptops/netbooks. It enables keyboard/SCI wake sources in `setup_wakeup_events()`, interprets EC SCI events and lid-open state in `wakeup_loongson()`, exports `yeeloong_report_lid_status`, and weakly disables/enables MFGPT around suspend. Risks are race/timing-related: EC queries happen during resume path, and lid reporting is deferred through delayed work because timekeeping is suspended.
