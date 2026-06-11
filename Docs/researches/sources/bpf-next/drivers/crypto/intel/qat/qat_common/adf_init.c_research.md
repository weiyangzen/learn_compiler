# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_init.c

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_init.c`
Purpose/role: central device lifecycle manager for init/start/stop/shutdown/restart and service registration. Important symbols: the global `service_table`, `adf_service_register/unregister()`, `adf_dev_{init,start,stop,shutdown,up,down,restart}()`, and the service event fanout for `ADF_EVENT_*`.
Dependencies/integration: orchestrates nearly every common subsystem here: ETR/admin/arbiter, AE firmware, IRQs, RAS, PFVF comms, heartbeat, rate limiting, telemetry, crypto/compression alg registration, debugfs, and sysfs groups. Risks/study notes: error unwinding is selective rather than fully transactional, some init calls are not checked (`adf_heartbeat_init()`), and service ordering is global-list order, so this file is the main place to study startup/shutdown coupling.
