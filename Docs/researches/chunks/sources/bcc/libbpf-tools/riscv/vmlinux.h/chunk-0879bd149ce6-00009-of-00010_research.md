## `sources/bcc/libbpf-tools/riscv/vmlinux.h`

Purpose: this chunk is part of a generated `vmlinux.h` for RISC-V, exposing kernel type layouts to libbpf/eBPF programs. It is data-only: mostly `struct`/`union`/typedef declarations, no executable logic. The visible slice is broad and kernel-ABI oriented, covering thermal, timekeeping, throttling, TLS/networking, tracing/ftrace payloads, TTY/UART, USB, and assorted subsystem internals.

Important symbols and configuration:
- Core thermal/time/block control types: `thermal_zone_device`, `thermal_cooling_device`, `thermal_trip*`, `throtl_data`, `throtl_grp`, `timekeeper`, `timer_list`, `tick_sched`, `time_namespace`.
- TLS and socket-adjacent kernel structs: `tls_context`, `tls_sw_context_{rx,tx}`, `tls_crypto_info*`, `udp_sock`, `udp6_sock`, `unix_sock`.
- Ftrace/tracepoint plumbing: `trace_array`, `trace_buffer`, `trace_event_call`, `trace_event_class`, `trace_event_file`, `trace_probe`, `tracepoint`, `tracer`, plus a very large set of `trace_event_data_offsets_*` and `trace_event_raw_*` payload structs.
- Device/driver ABI-heavy types: `tty_*`, `uart_*`, `urb`, `usb_device`, `usb_interface`, `usb_host_endpoint`, `usb_gadget`, `usb_hcd`, many USB descriptor structs marked `__attribute__((packed))`.
- Layout patterns worth noting for BPF consumers: flexible or zero-length tails (`foo[0]`), packed protocol descriptors, bitfields, embedded function pointers, and many forward references to other kernel structs/enums.

Dependencies:
- This chunk depends on scalar typedefs, enums, and forward declarations defined elsewhere in the same generated header, such as `struct task_struct`, `struct sock`, `enum thermal_trip_type`, `struct trace_entry`, `ktime_t`, `dev_t`, `gfp_t`, `pm_message_t`, and many subsystem-specific enums.
- The `trace_event_raw_*` types depend on the tracing core’s convention that `__data_loc_*` fields index variable-length payload data appended after the fixed struct body.
- USB/TTY/UART parts mirror Linux internal driver ABI, not stable userspace headers.

Integration role:
- In libbpf-tools, this header is the compile-time schema that lets eBPF programs read kernel objects and tracepoint payloads with CO-RE relocations.
- The especially dense `trace_event_raw_*` area is likely used by tracepoint-based BPF tools to decode event context without handwritten per-event structs.
- The USB/TTY/UART/network structs enable direct field access when probes attach to those subsystems’ kprobes, tracepoints, or BTF-enabled hooks.

Risks:
- High ABI drift risk: these layouts are kernel-version and arch specific; regenerated headers must match the target kernel/BTF.
- Many structs include function pointers and internal locks; BPF programs can usually inspect presence or surrounding state, but not meaningfully invoke or rely on unstable internals.
- Zero-length/flexible-array members and packed USB descriptors are easy places to misread size/alignment if a tool assumes normal C layout.
- The huge tracepoint surface means semantic mismatches are easy: `trace_event_data_offsets_*` only describe dynamic field offsets, while `trace_event_raw_*` hold the fixed payload prefix.
- Because this is only a partial chunk, relationships outside the visible slice should not be assumed.

Study notes:
- Treat this file as generated kernel-schema, not hand-maintained logic.
- For tracing work, focus first on `trace_event_call` / `trace_event_class` / `tracepoint`, then the relevant `trace_event_raw_*` payload struct for an event family.
- For device/protocol work, prioritize the packed USB descriptor structs and transport state structs (`urb`, `usb_device`, `tty_struct`, `uart_8250_port`) because those are most layout-sensitive.
- For BPF portability, prefer field-by-field CO-RE access rather than assuming full struct size or contiguous tail data layout.
