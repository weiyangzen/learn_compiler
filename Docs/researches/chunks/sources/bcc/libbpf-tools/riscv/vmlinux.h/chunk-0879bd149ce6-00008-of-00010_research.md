## `sources/bcc/libbpf-tools/riscv/vmlinux.h`

This chunk is part of an auto-generated `vmlinux.h` for RISC-V: a flattened mirror of Linux kernel BTF type information consumed by `libbpf-tools`. It is not hand-written subsystem logic; its purpose is to give BPF programs and related user-space tooling concrete C layouts for kernel structs, enums, bitfields, callback tables, and UAPI-visible records.

Important visible symbol families:
- SUNRPC/RPC transport and client types: `rpc_clnt`, `rpc_xprt`, `rpc_rqst`, `rpc_task_setup`, `rpc_xprt_ops`, `rpc_program`, `rpc_procinfo`, `svc_rqst`, `svc_serv`, `svc_xprt`, `sock_xprt`, `sunrpc_net`. These define client/server RPC object graphs, transport ops tables, request buffers (`xdr_buf`, `xdr_stream`), and per-net state.
- Messaging / IPC / device frameworks: `rpmsg_*`, `rpmb_*`, `rtc_*`, `sdhci_*`, `sdio_*`, `spi_*`, `spi_mem_*`, `spi_nor_*`, `serio*`, `swnode`, `syscon*`, `watchdog_device`. Most are driver-core-facing layout contracts with heavy use of ops tables.
- Scheduler / tasking / signal state: `rq`, `sched_*`, `task_struct`, `thread_struct`, `signal_struct`, `sighand_struct`, `rseq`, `rt_*`, `wake_q_*`. These are core kernel ABI-relevant layouts that tracing tools often read for scheduling, run queue, and task lifetime analysis.
- Storage and filesystem types: `scsi_*`, `super_block`, `super_operations`, `shmem_*`, `shmid_*`, `swap_*`, `shrinker*`.
- Security / policy / syscall mediation: `seccomp*`, `security_hook_list`, `security_list_options`, `selinux_*`, `sidtab*`, `task_security_struct`, `superblock_security_struct`.
- Networking protocol state: `sock*`, `socket`, `softnet_data`, `skb_*`, `sec_path`, `sctp_*`, `tcp_sock`, `tcp_info`, `tcp_congestion_ops`, `tc_*` traffic-control types, plus many UAPI headers like `sockaddr_nl`, `sockaddr_un`, `tcphdr`.

Dependencies and integration role:
- These declarations depend on many kernel primitive types defined elsewhere in `vmlinux.h`: `list_head`, `spinlock_t`, `atomic_t`, `kref`, `work_struct`, `timer_list`, `sk_buff`, `device`, `inode`, `sock`, `net`, `cred`, `page`, endianness aliases like `__be32`, and RISC-V arch state types such as `user_regs_struct` and `__riscv_*_ext_state`.
- Function-pointer members (`*_ops`, `*_driver`, `*_class_ops`) model kernel callback interfaces. In BPF they are mainly useful for field-offset awareness, not invocation.
- Zero-length/flexible arrays and packed/UAPI records (`char data[0]`, `frags[17]`, `__attribute__((packed))`) indicate binary layout sensitivity for tracing, perf decoding, and ioctl/netlink/syscall structure interpretation.

Risks:
- This file is kernel-version- and architecture-specific. Any tool that hardcodes these layouts without CO-RE/BTF relocation can break when fields move, bitfields change, or optional config alters struct shape.
- Large internal structs such as `task_struct`, `tcp_sock`, `sctp_association`, `rpc_xprt`, and `scsi_device` are especially unstable across kernel releases.
- Bitfields, anonymous unions, and packed structs create high offset/alignment risk if copied into non-BTF-aware code.
- Some types here are UAPI-ish while others are internal-only; mixing them can cause false assumptions about stability.

Study notes:
- Treat this file as a generated kernel type database, not as authoritative subsystem documentation.
- For learning, group fields by role: ownership/lifetime (`refcount_t`, `kref`), linkage (`list_head`, `rb_node`, `hlist_node`), callbacks (`*_ops`), buffers (`xdr_buf`, `sk_buff`, DMA buffers), and per-CPU/per-net/per-device anchoring.
- For BPF work, prefer reading only the specific fields you need and rely on BTF/CO-RE rather than assuming the full struct is stable.
- This chunk is especially valuable if the work item touches RISC-V signal context, scheduler/task tracing, SUNRPC, SCTP/TCP socket internals, SPI NOR, or ALSA SoC, because it exposes the exact field names and nesting used by the target kernel build.
