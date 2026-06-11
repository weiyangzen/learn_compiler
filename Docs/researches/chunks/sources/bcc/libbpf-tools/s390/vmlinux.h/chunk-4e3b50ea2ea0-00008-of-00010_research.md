## `sources/bcc/libbpf-tools/s390/vmlinux.h` (chunk)

**Purpose**
This chunk is a partial type dump for the s390 kernel ABI surface exposed to BPF/libbpf tooling. It is almost entirely `struct`/`union`/typedef layout data, not executable logic. The visible span covers major kernel domains: signals and tasks, sockets/network stack, storage/filesystem, device-mapper, timing, TPM/TLS, and a very large tracing/tracepoint schema block.

**Important symbols and configuration**
- Process/signal state: `signal_struct`, `sighand_struct`, `sigpending`, `sigframe`, `task_struct`, `thread_struct`, `thread_info`, `taskstats`.
- Socket/networking core: `socket`, `socket_wq`, `sock_*` helpers, `sk_buff` satellites like `skb_shared_info`, `skb_frag`, `sk_psock`, `softnet_data`.
- TCP/TLS: `tcp_sock`, `tcp6_sock`, `tcp_info`, `tcp_md5sig_key`, `tcp_ao_key`, `tls_context`, `tls_sw_context_rx`, `tls_sw_context_tx`, TLS crypto info structs.
- Filesystem/storage: `super_block`, `super_operations`, `swap_info_struct`, `swap_extent`, `squashfs_super_block`, `stripe_c`, `target_type`.
- Timing/core kernel: `timekeeper`, `tk_data`, `timer_base`, `timerfd_ctx`, `tick_sched`, `tmigr_*`.
- TPM/security: `tpm_chip`, `tpm_class_ops`, `tpm2_auth`, `tpm_header`, `superblock_security_struct`, `task_security_struct`.
- Tracing ABI: `trace_event*`, `trace_array`, `trace_buffer`, `trace_event_file`, then hundreds of `trace_event_data_offsets_*` and `trace_event_raw_*` structs for concrete tracepoint payloads.
- ABI-shaping details are explicit throughout: `__attribute__((packed))`, bitfields, flexible/zero-length arrays (`char data[0]`, `sig[0]`, `frags[17]`), endianness-tagged integers (`__be16`, `__le32`).

**Dependencies**
- The file depends on earlier declarations/types not shown in this chunk: `struct sock`, `struct sk_buff`, `struct inode`, `spinlock_t`, `ktime_t`, `atomic_t`, `list_head`, `rb_node`, `uuid_t`, etc.
- The visible structs are tightly coupled to kernel subsystems and arch-specific types, especially s390-specific items like `subchannel`, `schib`, `tpi_info`, `irb`, `orb`, `sysinfo_*`, `stp_*`, and `trace_event_raw_s390_*`.

**Integration role**
- This header’s job is to give BPF-side C code exact kernel type layouts so probes can read fields from live kernel objects and tracepoint payloads.
- The large tracepoint block is especially relevant for libbpf tools: `trace_event_raw_*` payload structs map directly to event records, while `trace_event_data_offsets_*` describe variable-length string/blob fields via `__data_loc_*` members.
- The presence of deep networking (`tcp_sock`, `skb_*`, `softnet_data`), scheduler/task (`task_struct`), and filesystem (`super_block`, ext4/btrfs/xfs trace payloads) coverage suggests this chunk supports many observability tools from one shared ABI header.

**Risks**
- Kernel-version fragility: these layouts are ABI-sensitive; field order, padding, bitfields, and array sizes must match the target kernel exactly.
- Arch specificity: this is clearly the s390 variant, so reusing it on another architecture would be unsafe.
- Flexible-array and `__data_loc_*` fields are easy to misread; they are not inline strings but offsets into event payload storage.
- Packed structs and bitfields (`signature_*`, `tcphdr`, `stp_*`, `teid`, many trace structs) can break naive access code.
- This is only a chunk, so many referenced definitions and any surrounding macros/helpers are outside view.

**Study notes**
- Read it as a schema file, not hand-written business logic.
- For tracing work, focus on the pairing:
  - `trace_event_data_offsets_*` tells you which dynamic fields exist.
  - `trace_event_raw_*` gives the fixed payload layout plus `__data_loc_*` handles.
- For network probes, the most important visible anchors are `task_struct`, `socket`/`sock` satellites, `skb_shared_info`, `tcp_sock`, and TLS structs.
- For filesystem probes, `super_block` plus ext4/btrfs/xfs trace payload structs are the key entry points.
- s390-specific observability work should pay attention to `subchannel`, `sysinfo_*`, `stp_*`, and `trace_event_raw_s390_*`, since those are architecture-unique surfaces in this chunk.
