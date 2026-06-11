## `sources/bcc/libbpf-tools/powerpc/vmlinux.h` (partial chunk)

This chunk is part of a generated `vmlinux.h` type dump for PowerPC kernels, not handwritten program logic. Its purpose is to expose kernel data-layout metadata to BPF/libbpf tooling so probes can read in-kernel objects by field name and offset. The chunk is especially dense with subsystem state structs rather than helper macros or functions.

Important visible symbols fall into several clusters:
- Scheduler/process state: `task_struct`, `thread_struct`, `thread_info`, `sched_class`, `sched_domain`, `sched_entity`, `signal_struct`, `sighand_struct`, `taskstats`, `task_group`. These are core for tracing task lifecycle, scheduling, CPU time, NUMA, and signal behavior.
- Networking: `rtable`, `rtnl_*`, `socket`, `sock_xprt`, `softnet_data`, `sk_buff`-adjacent structs, plus very large SCTP/TCP surfaces such as `sctp_association`, `sctp_chunk`, `sctp_transport`, `sctp_sock`, `tcp_sock`, `tcp_info`, `tcp_request_sock`, `tcphdr`. These provide protocol state layouts that BPF probes often inspect.
- Storage/block/filesystem: `rq_qos`, `rtc_device`, `scsi_*`, `sg_*`, `super_block`, `shmem_*`, `swap_info_struct`, `shrinker`. These cover queueing, SCSI command flow, scatter/gather I/O, VFS state, and memory-backed filesystems.
- Security/isolation: `seccomp_*`, `security_list_options`, `security_hook_list`, `selinux_*`, `sidtab`, `superblock_security_struct`, `task_security_struct`. This is the LSM/seccomp ABI surface relevant to security tracing.
- Tracing/instrumentation: `trace_array`, `trace_event_call`, `trace_event_class`, `trace_buffer`, and many `trace_event_data_offsets_*` structs. Those offset structs are generated metadata for tracepoint payload string/dynamic-field locations.
- PowerPC-specific ABI/kernel details: `sigcontext`, `rt_sigframe`, `systemcfg`, `thread_struct`, `rtas_*`, `smp_ops_t`, `slb_shadow`. These are architecture-specific and are likely the main reason this file lives under `powerpc/`.

Dependencies are entirely structural: nearly every type references other kernel core types (`list_head`, `rb_node`, `callback_head`, `spinlock_t`, `atomic_t`, `wait_queue_head_t`, `sock`, `sk_buff`, `net_device`, `inode`, `device`, `page`, `timer_list`). The file acts as a transitive type graph for kernel memory layout, with forward declarations used where full definitions are elsewhere in the generated header.

Integration role: for `bcc/libbpf-tools`, this header is the compile-time contract between BPF C programs and the running PowerPC kernel’s BTF-described layouts. The value is ABI shape, not behavior. Any tool reading `task_struct`, `tcp_sock`, `scsi_cmnd`, `super_block`, or `trace_event_call` fields depends on these exact definitions matching the target kernel.

Risks:
- Extremely version- and arch-sensitive. These layouts are not stable kernel UAPI.
- Heavy use of bitfields, flexible arrays, packed structs, and embedded unions (`sctp_*`, `tcp_*`, `trace_event_data_offsets_*`, `sg_io_v4`, `tpm_*`) makes naive field access brittle.
- This is only a partial chunk, so some referenced types/macros/enum meanings are outside view.
- Generated placeholders like repeated anonymous `long: 64;` padding indicate alignment-sensitive BTF output; they are useful for offsets but poor for human reasoning.

Study notes:
- Treat this as a lookup table, not source to modify.
- Start from anchor structs you actually need (`task_struct`, `tcp_sock`, `sctp_association`, `scsi_cmnd`, `super_block`, `trace_event_call`) and follow only directly referenced fields.
- For BPF work, prioritize fields that are likely read by probes and avoid depending on rarely-used tail fields or packed protocol payload structs unless necessary.
