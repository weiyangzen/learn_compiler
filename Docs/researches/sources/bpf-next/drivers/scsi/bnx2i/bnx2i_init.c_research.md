# Research: sources/bpf-next/drivers/scsi/bnx2i/bnx2i_init.c

Source group: `group-003190-b35870a775de`
Grouped report: `Docs/researches/groups/group-003190-b35870a775de_research.md`

## `sources/bpf-next/drivers/scsi/bnx2i/bnx2i_init.c`
Purpose: module/bootstrap logic for `bnx2i`: adapter discovery/registration with CNIC, module params, transport registration, start/stop lifecycle, per-CPU completion-thread setup, and stats export.

Important symbols/configuration: module params `event_coal_min`, `event_coal_div`, `en_tcp_dack`, `error_mask1/2`, `sq_size`, `rq_size`; adapter registry `adapter_list`; entry points `bnx2i_ulp_init/exit`, `bnx2i_start/stop`, `bnx2i_get_stats`, CPU hotplug handlers, and module init/exit.

Dependencies: `bnx2i.h`, CNIC driver registration, iSCSI transport registration, CPU hotplug, kernel threads, PCI/CNIC device identity.

Integration role: owns driver-global lifecycle. It registers the iSCSI transport and CNIC ULP, allocates `bnx2i_hba` instances per CNIC device, starts firmware init when networking is ready, and manages shutdown ordering around offloaded endpoints.

Risks: shutdown is cooperative and timeout-based; `bnx2i_stop()` waits for offload/destroy lists and active endpoints, then may force chip cleanup. Module params directly affect hardware queue sizing and protocol error masking, so misconfiguration changes runtime behavior materially. The visible subset references `bnx2i_alloc_hba/free_hba`, `bnx2i_drop_session`, and transport objects defined elsewhere.

Study notes: this file explains the top-level control flow and tunables. Read it before `bnx2i_hwi.c` if you need the lifecycle context for when queue resources and firmware handshakes happen.
