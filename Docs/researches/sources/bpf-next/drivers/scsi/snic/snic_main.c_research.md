# Research: sources/bpf-next/drivers/scsi/snic/snic_main.c

Source group: `group-003279-e447ae7003c9`
Grouped report: `Docs/researches/groups/group-003279-e447ae7003c9_research.md`

## `sources/bpf-next/drivers/scsi/snic/snic_main.c`
- Purpose: module entry/exit and PCI probe/remove path for the full SNIC HBA, including PCI enablement, vNIC discovery, queue/resource setup, mempool/cache creation, interrupt bring-up, firmware handshake, SCSI host registration, discovery start, and unwind/remove cleanup.
- Important symbols/deps: `snic_probe`, `snic_remove`, `snic_add_host`, `snic_cleanup`, `snic_global_data_init/cleanup`, `snic_host_template`, module parameters `snic_log_level` and `snic_max_qdepth`; depends on nearly every other SNIC/vNIC component.
- Risks/study notes: this is the integration hub and the most important file for lifecycle study; error unwinding is long and stateful; the module only warns/taints on non-`x86_64` instead of refusing load, which matches the host-size assumptions visible in protocol structs.
