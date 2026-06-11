# Research: sources/bpf-next/drivers/hwmon/xgene-hwmon.c

Source group: `group-001900-f9823a0e8e74`
Grouped report: `Docs/researches/groups/group-001900-f9823a0e8e74_research.md`

## `sources/bpf-next/drivers/hwmon/xgene-hwmon.c`
Platform hwmon driver for APM X-Gene SoCs, sourcing temperature and power data from a remote SLIMpro/PCC mailbox protocol instead of local MMIO sensor registers. Core elements are `struct xgene_hwmon_dev`, mailbox/PCC read paths (`xgene_hwmon_rd()`, `xgene_hwmon_pcc_rd()`), register-map reads over messages, async notification handling with `kfifo` + workqueue, and sysfs attributes for SoC temperature, critical alarm, CPU power, and IO power. It depends on mailbox, ACPI PCC, OF/ACPI matching, completions, and workqueues. Risks are concurrency-heavy: probe-time interrupt races, sync-vs-async message classification, timeout handling, and early-PCC callback behavior are the areas to trace closely.
