# Research: sources/bpf-next/drivers/devfreq/hisi_uncore_freq.c

Source group: `group-001256-9a950456fd41`
Grouped report: `Docs/researches/groups/group-001256-9a950456fd41_research.md`

## `sources/bpf-next/drivers/devfreq/hisi_uncore_freq.c`
- HiSilicon uncore frequency driver: ACPI/PCC-backed devfreq domain that queries firmware for capabilities, operating mode, and platform frequencies, then drives rate changes with PCC mailbox commands instead of direct clocks/regulators.
- Important symbols: `hisi_uncore_cmd_send()` serializes access to PCC shared memory, enforces minimum turnaround time, rings the mailbox, polls for completion/error, and copies back `u32` payloads; probe builds dynamic OPPs from firmware (`GET_PLAT_FREQ_NUM/BY_IDX`), optionally registers a pseudo `hisi_platform` governor for firmware-controlled mode, and exposes `related_cpus` sysfs.
- Integration/risk notes: command ABI is firmware-specific and frequency units are MHz over PCC but Hz in devfreq; global `hisi_platform_gov_usage` reference-counts one shared governor across devices; `related-package` / `related-cluster` parsing depends on firmware properties and falls back only from `-EINVAL`.
