# Research: sources/bpf-next/drivers/cpufreq/loongson3_cpufreq.c

Source group: `group-001217-4d2bbaffc30d`
Grouped report: `Docs/researches/groups/group-001217-4d2bbaffc30d_research.md`

## `sources/bpf-next/drivers/cpufreq/loongson3_cpufreq.c`
- Purpose: Loongson-3 cpufreq driver using a mailbox/SMC-like firmware service interface to query and set DVFS levels.
- Important symbols: `union smc_message`, `do_service_request()`, per-CPU `struct loongson3_freq_data`, `cpufreq_mutex[MAX_PACKAGES]`, and firmware command/feature IDs.
- Key logic: `do_service_request()` serializes per-package access to IOCSR mailbox registers, triggers a soft interrupt, polls for completion, and returns firmware-provided values. `configure_freq_table()` builds per-CPU tables from firmware levels and boost thresholds.
- Dependencies/configuration: LoongArch IOCSR registers, package/core topology from `cpu_data[]`, cpufreq boost support, platform device `"loongson3_cpufreq"`.
- Integration role: probe enables DVFS/boost firmware features, registers the cpufreq driver, and shares one discovered frequency table across sibling CPUs in a policy.
- Risks: mailbox protocol failures collapse to `-EPERM`; polling loop has fixed retry budget; per-CPU/shared-table lifetime is tied to `devm` allocation on the platform device.
- Study notes: the firmware protocol is the main subject here. Trace probe -> feature enable -> table discovery -> target-setting by firmware level index.
