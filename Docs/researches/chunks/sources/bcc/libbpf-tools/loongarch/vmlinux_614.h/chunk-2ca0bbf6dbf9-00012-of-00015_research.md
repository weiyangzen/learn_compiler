## `sources/bcc/libbpf-tools/loongarch/vmlinux_614.h`

This chunk is a generated kernel type-layout header segment, not handwritten logic. Its purpose is to expose exact LoongArch Linux 6.14-era struct/enum ABI needed by BPF/libbpf tooling to compile and read kernel memory safely. The visible region is heavily networking- and tracing-oriented, plus some thermal/timekeeping internals.

Important symbols and layout groups:
- Traffic control / qdisc / classifier ABI: `tcf_block_ext_info`, `tcf_chain`, `tcf_proto`, `tcf_proto_ops`, `tcf_exts`, `tcf_mirred`, `tcf_pedit`, `tcf_qevent`, `tcmsg`, `tcx_entry`, `tcx_link`. These define classifier chains, action arrays, template hooks, offload callbacks, and qdisc/BPF attachment points.
- TCP/TLS socket state: `tcp_sock`, `tcp6_sock`, `tcp_info`, `tcp_md5sig_key`, `tcp_ao_key`, `tcp_fastopen_*`, `tcp_request_sock_ops`, `tcp_skb_cb`, `tcphdr`, `tls_context`, `tls_prot_info`, `tls_crypto_info*`, `tls_sw_context_rx`, `tls_sw_context_tx`, `tlsdev_ops`. These are ABI-critical for BPF programs or tools that inspect connection state, congestion control, auth options, TLS offload, or skb metadata.
- Thermal, timing, scheduler-adjacent internals: `thermal_cooling_device*`, `thermal_zone_device*`, `thread_info`, `throtl_*`, `tick_sched`, `timekeeper`, `timer_base`, `timerfd_ctx`, `tmigr_*`. These support observability of kernel subsystems but also show how broad this header’s kernel surface is.
- Packet mmap / tracing ABI: `tpacket*`, `trace_array`, `trace_buffer`, `trace_event_call`, `trace_event_class`, `trace_event_file`, `trace_event_fields`, then a very large run of `trace_event_data_offsets_*` and `trace_event_raw_*` structs for ftrace/perf event payloads.

Dependencies and integration role:
- The header depends on many kernel core types already declared elsewhere in the same generated file: `struct sk_buff`, `struct sock`, `struct net_device`, `struct list_head`, `struct callback_head`, `spinlock_t`, `refcount_t`, `ktime_t`, `struct module`, etc.
- Integration is structural rather than behavioral: BPF programs and low-level tooling include these definitions so field offsets, flexible-array tails, bitfields, and nested structs match the running kernel’s BTF/layout expectations.
- The `trace_event_data_offsets_*` / `trace_event_raw_*` pairs are especially relevant for decoding tracepoint payloads. The `__data_loc_*` fields signal variable-length string/blob storage conventions used by tracepoints.

Risks:
- This file is highly ABI-sensitive. Any manual edits can silently break CO-RE assumptions, tracepoint decoding, or direct field reads from kernel memory.
- Many structs use bitfields, zero-length/flexible arrays, anonymous unions/structs, and arch-dependent padding (`long: 64`, cacheline markers). These are easy to misread and unsafe to re-declare independently.
- The chunk is only a partial view; several types are incomplete here, so conclusions should stay at layout/interface level rather than subsystem behavior.

Study notes:
- Treat `tcf_*`, `tcp_*`, `tls_*`, `tpacket*`, and `trace_event_*` as the highest-value clusters in this chunk for libbpf tools work.
- For tracepoints, map three layers together: event registry (`trace_event_call`/`trace_event_class`), dynamic-field metadata (`trace_event_data_offsets_*`), and actual payload layout (`trace_event_raw_*`).
- For socket research, `tcp_sock` + `tcp_info` + `tcp_skb_cb` + `tls_context` capture most of the observable transport/TLS state exposed here.
- The naming and content strongly suggest this header is generated from kernel type metadata; it should be studied as a machine-produced ABI mirror, not as a source of control flow.
