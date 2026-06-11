## `sources/bcc/libbpf-tools/loongarch/vmlinux.h`

Purpose: this is a generated kernel type mirror for LoongArch, used by `libbpf-tools` BPF programs to compile against kernel BTF/CO-RE layouts. This chunk is not algorithmic code; it is a dense ABI/type surface covering many kernel subsystems.

Important symbols/configuration:
- Storage/filesystems: `scrub_ctx`, `send_ctx`, many `scsi_*`/`sg_*` types, `squashfs_*`, `super_block`, `super_operations`.
- Networking/protocols: `sctp_*` families (`sctp_association`, `sctp_chunk`, `sctp_transport`, `sctp_sock`), `sk_buff` helpers, `softnet_data`, `sock_*`.
- Security/LSM/seccomp: `seccomp*`, `security_hook_list`, huge `union security_list_options`, SELinux types (`selinux_state`, `sidtab`, `task_security_struct`).
- Scheduler/task state: `task_struct`, `thread_struct`, `signal_struct`, `taskstats`, `task_group`.
- Device/driver frameworks: `spi_controller`, `spi_mem_op`, `sfp*`, `stmmac_*`, `tb_*` (Thunderbolt), `tc_*` qdisc/offload structs.
- ABI/wire-layout-sensitive items are marked by bitfields, flexible arrays, and `__attribute__((packed))` types such as `sctp_paddrparams`, `sctp_signed_cookie`, Thunderbolt DROM/XDomain headers.

Dependencies:
- Nearly every definition depends on core kernel primitives already declared elsewhere in the header: `list_head`, `spinlock_t`, `mutex`, `atomic_t`, `refcount_t`, `work_struct`, `timer_list`, `sk_buff`, `device`, `inode`, `file`, `net_device`.
- Many structs embed function-pointer vtables (`*_ops`, `*_template`, `target_type`, `scsi_host_template`, `stmmac_ops`, `svc_xprt_ops`), showing subsystem entry points that BPF code may observe indirectly.

Integration role:
- Provides compile-time field/type knowledge for tracing tools that inspect kernel memory safely with CO-RE relocations.
- This slice especially enables observability of storage I/O, networking/SCTP flows, seccomp/LSM state, scheduling/task metadata, and NIC/driver internals.

Risks:
- These are internal kernel layouts, not stable source APIs. Direct offset assumptions are fragile without CO-RE.
- Bitfields, flexible arrays (`[0]`), packed structs, and unions make cross-version/arch interpretation error-prone.
- `task_struct`, `security_hook_list`, `stmmac_priv`, `tb_switch`, and `sctp_association` are especially large and volatile; partial field reads are safer than broad struct mirroring in BPF logic.
- Generated `vmlinux.h` can drift from the runtime kernel if not regenerated from matching BTF.

Study notes:
- Treat this chunk as a map of probe-able state, not business logic.
- Prioritize anchor structs by subsystem: `scsi_device`/`scsi_cmnd`, `sctp_association`/`sctp_chunk`, `seccomp_filter`, `task_struct`, `spi_controller`, `stmmac_priv`, `tb_switch`, `tc_action`.
- Vtable structs (`*_ops`, `*_template`) identify subsystem behavior boundaries; state-holder structs identify what a probe can read.
- Separate kernel-internal state structs from user/kernel ABI carriers like `snd_*` ioctl payloads, `statx`, `signalfd_siginfo`, `sg_io_hdr`, and `tc_*_offload` payloads.
