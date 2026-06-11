# Research: sources/bpf-next/arch/powerpc/kernel/mce.c

Source group: `group-000821-d521aeff663a`
Grouped report: `Docs/researches/groups/group-000821-d521aeff663a_research.md`

## `sources/bpf-next/arch/powerpc/kernel/mce.c`
Purpose: common machine-check event recording, notifier dispatch, deferred processing, and formatted reporting.

Important symbols/configuration: `save_mce_event()` records per-CPU nested MCE data in `local_paca->mce_info`; `get_mce_event()` / `release_mce_event()` expose the current event; `machine_check_queue_event()` and UE-specific queueing defer work until safer contexts; `mce_run_irq_context_handlers()` drains queued logging and schedules UE processing; `machine_check_print_event_info()` renders typed events. `MAX_MC_EVT`, `CONFIG_MEMORY_FAILURE`, and notifier registration shape behavior.

Dependencies/integration: relies on PACA-resident `mce_info`, irq-work raising, blocking notifier chains, memory failure handling, and platform hooks like `ppc_md.machine_check_log_err`.

Risks: nested-event counters can exceed buffer capacity intentionally, after which events are silently dropped; deferred UE handling distinguishes “ignore_event” fixup cases from true memory failure escalation; printing and queue draining run outside the real-mode early handler by design.

Study notes: the real-time path is “decode elsewhere, record here”; study queue semantics separately for unrecoverable generic events vs UE events with physical-address follow-up.
