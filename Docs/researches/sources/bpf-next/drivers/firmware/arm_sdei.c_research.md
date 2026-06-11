# Research: sources/bpf-next/drivers/firmware/arm_sdei.c

Source group: `group-001291-9bb225de3b41`
Grouped report: `Docs/researches/groups/group-001291-9bb225de3b41_research.md`

## `sources/bpf-next/drivers/firmware/arm_sdei.c`
- Purpose: firmware-facing implementation of ARM SDEI, managing shared and per-CPU delegated exception events via SMCCC `SMC`/`HVC` calls.
- Important symbols: global conduit hook `sdei_firmware_call`, event container `struct sdei_event`, list/lock pair `sdei_events_lock` + `sdei_list_lock`, event lifecycle APIs (`sdei_event_register/enable/disable/unregister()`), and platform lifecycle hooks (`sdei_cpuhp_*`, PM notifier, reboot notifier).
- Dependencies/integration: uses ARM SMCCC, CPU hotplug, CPU PM, reboot notifier, ACPI/DT discovery, and GHES integration; probe chooses conduit from DT `method` or ACPI PSCI behavior; exports GHES helpers and event APIs used by architecture/error-handling code.
- Risks/study notes: global interface state is intentionally torn down by `sdei_mark_interface_broken()`, after which calls silently map to `-EIO`; lock ordering is explicit and important (mutex before spinlock); private events are re-registered through CPU cross-calls, so CPU online/offline and NMI context restrictions materially affect correctness.
