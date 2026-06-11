## `sources/bcc/libbpf-tools/arm64/vmlinux_614.h`

This chunk is a generated kernel type-layout header segment, not hand-written logic. Its purpose is to expose concrete C struct/union/type layouts for an ARM64 kernel build so BPF/libbpf tooling can compile against kernel memory layouts and trace record formats. The visible slice is dominated by kernel subsystem data structures plus a very large tracing schema surface.

Important symbols in this chunk fall into a few clusters:
- TLS/kernel networking state: `tls_context`, `tls_sw_context_rx`, `tls_sw_context_tx`, `tls_crypto_info*`, `tls_prot_info`, `tls_handshake_*`, `tls_strparser`.
- TPM/security/device state: `tpm_chip`, `tpm_class_ops`, `tpm2_*`, `tpm_space`, `tpm_buf`, `tpm_header`.
- Tracing core metadata: `trace_array`, `trace_buffer`, `trace_event`, `trace_event_call`, `trace_event_class`, `trace_event_file`, `tracepoint`, `tracer`, `tracer_flags`, `trace_probe`, `trace_uprobe`.
- Trace event payload schemas: many `trace_event_data_offsets_*` structs and matching `trace_event_raw_*` structs for subsystems such as block I/O, ext4, NFS/RPC, io_uring, KVM, scheduler, MM/VMSCAN, XDP, USB, thermal, workqueue, etc.
- Misc subsystem structs also appear, e.g. `tmio_mmc_host`, `tmigr_*`, `transaction_s`, `tsens_*`.

Dependencies are overwhelmingly on kernel-internal types defined elsewhere in this same generated header or the kernel UAPI/type universe: `struct sock`, `struct sk_buff`, `struct list_head`, `struct work_struct`, `struct device`, `struct trace_entry`, `atomic_t`, `refcount_t`, endianness types like `__be32`, and many subsystem enums. The `trace_event_raw_*` records depend on the tracing ABI convention where variable-length strings/buffers are referenced via `__data_loc_*` fields, paired with corresponding `trace_event_data_offsets_*` helper structs.

Integration role: this file is effectively ABI glue for low-level observability tools. In this slice, the most important integration surface is tracing. `trace_event_call`/`trace_event_class`/`tracepoint` describe event registration and formatting, while the `trace_event_raw_*` structs encode the binary payload layouts that tracing and BPF readers must interpret correctly. The presence of subsystem-specific raw event structs for ext4, NFS, RPC, io_uring, KVM, MM, scheduler, and networking indicates this header is used to let tools read kernel event payloads and internal state with exact field offsets.

Risks:
- Layout fragility: every struct here is kernel-version and arch specific. Any drift between this header and the running kernel can break BPF field reads silently.
- Variable-length trace payloads: `__data_loc_*` fields are offsets/length encodings, not direct pointers; misuse will decode trace records incorrectly.
- Forward declarations and opaque pointers: many members are only meaningful with companion definitions elsewhere in the header.
- Generated-header noise: the file is huge and repetitive, so researchers should distinguish core tracing infrastructure types from per-event payload declarations.

Study notes:
- Treat `trace_event_data_offsets_*` as metadata for dynamic fields and `trace_event_raw_*` as the actual binary event record layout.
- Start from `trace_event_call`, `trace_event_class`, `trace_event_file`, `tracepoint`, and `tracer` to understand the tracing framework, then inspect a concrete family like `trace_event_raw_ext4_*` or `trace_event_raw_sched_*`.
- For networking/TLS and TPM areas, this chunk gives memory layout only; behavior lives elsewhere. The value here is field presence/order for probes, not algorithms.
