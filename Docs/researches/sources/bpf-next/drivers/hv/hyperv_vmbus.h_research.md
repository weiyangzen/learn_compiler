# Research: sources/bpf-next/drivers/hv/hyperv_vmbus.h

Source group: `group-001876-a250391d6f6f`
Grouped report: `Docs/researches/groups/group-001876-a250391d6f6f_research.md`

## `sources/bpf-next/drivers/hv/hyperv_vmbus.h`
Purpose: primary internal Hyper-V VMBus header for Linux guest-side bus/channel management. It defines monitor-page layout, per-CPU SynIC context, global `hv_context`/`vmbus_connection`, ring-buffer APIs, device/channel lifecycle entry points, utility-service hooks, and testing/sysfs helpers.

Important symbols/configuration: `HV_UTIL_TIMEOUT`/`HV_UTIL_NEGO_TIMEOUT`; `hv_monitor_page` layout mirrors hypervisor ABI; `hv_per_cpu_context` distinguishes host-visible SynIC pages from paravisor-only pages and adds `post_msg_page` for TDX/paravisor `HVCALL_POST_MESSAGE`; `vmbus_connection` centralizes interrupt pages, monitor pages, channel tables, workqueues, suspend bookkeeping, and offer-delivery completions; `vmbus_signal_eom()` conditionally writes `HV_MSR_EOM` vs `hv_para_set_synic_register()` for confidential guests.

Dependencies/integration: tightly coupled to `asm/mshyperv.h`, `linux/hyperv.h`, `hyperv/hvhdk.h`, channel/device types declared elsewhere, and `CONFIG_HYPERV_VMBUS` / `CONFIG_HYPERV_TESTING`. This header is the contract between VMBus core, Hyper-V util drivers, interrupt paths, and ring-buffer code.

Risks: many structures are ABI-shaped and page-layout-sensitive; incorrect sizing/alignment would break hypercalls or monitor-page parsing. Concurrency is explicit: `channel_mutex`, `spinlock_t`, atomics, per-CPU pages, and the `vmbus_signal_eom()` compare-exchange are all correctness-critical. Confidential-VM branches mean call paths differ materially by isolation mode.

Study notes: track how `relid` mapping, interrupt pages, and offer workqueues interact in implementation files; `hv_is_allocated_cpu()`/`hv_clear_allocated_cpu()` imply CPU assignment state is derived from perf channels rather than standalone ownership metadata.
