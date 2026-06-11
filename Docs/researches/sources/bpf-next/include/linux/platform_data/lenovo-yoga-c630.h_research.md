# Research: sources/bpf-next/include/linux/platform_data/lenovo-yoga-c630.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/lenovo-yoga-c630.h`
Purpose: shared EC/UCSI interface header for Lenovo Yoga C630 subdrivers. Key symbols: module/device names, EC read helpers, notifier registration, UCSI buffer-size constants, UCSI read/write/version helpers, and Lenovo EC event IDs. Integration role is a common internal API between the EC core and function drivers like UCSI and power-supply. Risks/study: fixed request/response sizes are ABI-like; event IDs are magic constants that consumers must match exactly.
