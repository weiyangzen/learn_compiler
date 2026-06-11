# Research: sources/bpf-next/arch/sparc/kernel/ds.c

Source group: `group-000888-b06865d45377`
Grouped report: `Docs/researches/groups/group-000888-b06865d45377_research.md`

## `sources/bpf-next/arch/sparc/kernel/ds.c`
Purpose: Sun LDOM domain-services driver over LDC for machine-description updates, shutdown/panic requests, CPU DR, PRI, and var-config services. Important symbols: `struct ds_info`, `struct ds_cap_state`, message structs (`ds_*`), `ds_states_template`, handshake states `DS_HS_*`, capability states `CAP_STATE_*`, `ldom_set_var()`, `ldom_reboot()`, `ldom_power_off()`. Dependencies: LDC transport (`ldc_*`), hypervisor calls, machine description APIs (`mdesc_*`), CPU hotplug, reboot/poweroff, kthread/work queueing. Integration role: probes a `vio` `"domain-services-port"` device, handshakes with the manager, registers per-service handlers, and serializes wire I/O with `ds_lock` while deferring `DS_DATA` processing to `ds_thread()`. Risks/study notes: message parsing is trust-heavy on `tag->len`; `ds_data()` queue insertion happens while `ds_event()` holds `ds_lock` but without an inner lock around `ds_work_list`; `ldom_set_var()` busy-waits on global doorbell state shared across all domains, so concurrency/domain isolation is weak by design.
