# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal-hmi.c

Source group: `group-000846-0371127538d5`
Grouped report: `Docs/researches/groups/group-000846-0371127538d5_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-hmi.c`
- Purpose: OPAL Hypervisor Maintenance Interrupt event collection, deferred logging, and fatal escalation for unrecovered events.
- Important symbols/config: `opal_handle_hmi_event()` notifier queues `OpalHMIEvent` copies, `hmi_event_handler` workqueue drains them, and a family of printers decode core/NX/NPU checkstop reasons.
- Dependencies/integration: registered through OPAL message notifier for `OPAL_MSG_HMI_EVT`; fatal unrecovered events end in `pnv_platform_error_reboot()`. It also drains any remaining OPAL HMI messages before panic-like reboot.
- Risks/study notes: logging is version- and severity-aware, with ratelimiting for harmless events; the file assumes specific firmware event layouts and reason bit definitions. The deferred-work pattern avoids doing heavy formatting in interrupt context while still preserving fatal disposition handling.
