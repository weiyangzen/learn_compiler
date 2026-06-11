## `sources/bcc/libbpf-tools/loongarch/vmlinux_614.h`

This chunk is a mid-file slice of an auto-generated `vmlinux.h`-style kernel type header for LoongArch, intended to expose kernel BTF-derived C layouts to `libbpf-tools`. Its purpose is ABI description, not behavior: it defines struct/union/type layouts that BPF programs and user-space loaders can reference for CO-RE relocation and field access.

Important visible symbol groups:
- USB/storage/filesystem/networking: `ohci_hcd`, `ovl_*`, `p9_*`, `packet_*`, `page_pool*`, `phy_*`, `phylink*`, `rds_*`, `rpc_*`, `rio_*`, `sas_*`.
- Device/bus/core kernel objects: `pci_*`, `platform_*`, `pwm_*`, `power_supply*`, `proc_*`, `regmap*`, `reset_control*`, `request*`, `request_queue`.
- Tracing/perf/scheduler/mm: `perf_*`, `pmu`, `ring_buffer_*`, `rcu_*`, `rq`, `sched_*`, `zone`, `pglist_data`, `scan_control`.
- Userspace ABI-facing structs: `perf_event_attr`, `sigcontext`, `ucontext`, `ptp_*`, `rtc_*`, `rusage`, `pollfd`, `sadb_*`, `rtmsg`.

Dependencies and shape:
- Nearly every definition depends on core kernel types declared elsewhere in the same generated header: `spinlock_t`, `list_head`, `rb_node`, `atomic_t`, `device`, `net_device`, `file`, `inode`, `work_struct`, `timer_list`, `mutex`, `wait_queue_head_t`, `refcount_t`, and subsystem enums.
- The chunk contains many function-pointer vtables and driver ops tables (`pci_driver`, `platform_driver`, `phy_driver`, `pwm_ops`, `rpc_xprt_ops`, `sched_class`), which matter because BTF consumers may inspect embedded ops pointers or enclosing objects.
- A large number of flexible-array and packed ABI structs appear here (`ovl_fb`, `p9_rdir`, `perf_branch_stack`, `proc_dir_entry.inline_name`, `ptp_header`, `rds_*` packed records), so exact field order/alignment is significant.

Integration role in the repo:
- In `bcc/libbpf-tools`, this header is typically included by BPF probes/tools instead of depending on in-tree kernel headers.
- The file gives a frozen kernel-layout snapshot for a specific kernel/arch combination; tools built against it rely on CO-RE/BTF compatibility rather than source-level kernel header inclusion.
- This specific slice covers many runtime-observable subsystems often traced by BPF: block I/O, networking, perf, scheduler, RCU, procfs, PHY/phylink, and RPC/RDS.

Risks:
- Strong kernel-version coupling: struct layouts like `task_struct`-adjacent scheduler types, `request_queue`, `perf_event`, `pci_dev`, `phy_device`, and `rpc_xprt` are highly version-sensitive.
- Arch specificity: this is under `loongarch/`; field layout assumptions may not match x86/arm headers even when names do.
- Generated-header maintenance risk: manual edits would be fragile and likely lost on regeneration.
- This chunk is partial, so any missing surrounding typedefs/macros/enums must not be guessed when consuming it.

Study notes:
- Treat this as a type database. The most useful reading strategy is by subsystem cluster, not linearly.
- For BPF work, prioritize structs that are stable access roots: `request`, `request_queue`, `perf_event`, `pci_dev`, `phy_device`, `rpc_clnt`, `rq`, `rcu_data`, `zone`.
- Watch for embedded locks, refcounts, lists, and flexible arrays; those usually mark lifetime/concurrency boundaries and are the highest-risk fields for tracing code.
- Because there are no functions here, semantic meaning must come from field names and subsystem conventions only; behavior should be confirmed in the actual kernel implementation before relying on any field.
