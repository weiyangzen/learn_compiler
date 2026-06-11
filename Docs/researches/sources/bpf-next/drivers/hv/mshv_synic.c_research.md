# Research: sources/bpf-next/drivers/hv/mshv_synic.c

Source group: `group-001876-a250391d6f6f`
Grouped report: `Docs/researches/groups/group-001876-a250391d6f6f_research.md`

## `sources/bpf-next/drivers/hv/mshv_synic.c`
Purpose: SynIC setup and interrupt handling for `mshv_root`, including intercept messages, scheduler wakeups, doorbell delivery, and async hypercall completion.

Important symbols/configuration: per-CPU `struct hv_synic_pages` caches remapped SynIC message/event/event-ring pages. `mshv_isr()` reads the interception SINT message slot and dispatches to doorbell, scheduler, async-completion, or intercept handlers, then acks with `HV_MSR_EOM` when handled. Doorbells consume queued port IDs from event rings via `synic_event_ring_get_queued_port()`. Scheduler messages support both bitset and pair encodings to `kick_vp()` waiters. CPU hotplug hooks program `SIMP`, `SIEFP`, `SIRBP`, two SINTs, and `SCONTROL`. ARM64 fallback code can derive a Linux IRQ for the reserved SINT vector when `HYPERVISOR_CALLBACK_VECTOR` is absent.

Dependencies/integration: relies on `mshv_partition_find()`, port-table lookup, VP wake queues, eventfd ack notifiers, Hyper-V MSR helpers, CPU hotplug, reboot notifiers, and the Hyper-V handler registration installed in `mshv_root_main.c`.

Risks: interrupt handling assumes partition/VP objects stay valid under RCU; incorrect teardown ordering would be catastrophic. `mshv_intercept_isr()` trusts `HVMSG_OPAQUE_INTERCEPT` and directly indexes `partition->pt_vp_array[vp_index]`. SynIC page remapping via `memremap()`/`memunmap()` is per-CPU and tied to CPUHP state; failures mid-init require precise rollback. `synic_event_ring_get_queued_port()` uses manual ring state manipulation and memory barriers, so off-by-one or ordering bugs would drop notifications.

Study notes: pair this with `mshv_portid_table.c` and `mshv_eventfd.c` for doorbells, and with `mshv_root_main.c` for how `kick_vp()` drives VP run-loop wakeups.
