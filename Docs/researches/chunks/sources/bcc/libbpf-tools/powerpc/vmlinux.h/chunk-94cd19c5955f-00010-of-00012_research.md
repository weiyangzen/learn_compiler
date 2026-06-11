## `sources/bcc/libbpf-tools/powerpc/vmlinux.h`

This chunk is an auto-generated kernel type mirror centered on tracing and ABI layout. The dominant content is `trace_event_data_offsets_*` metadata and `trace_event_raw_*` payload structs for hundreds of tracepoints, followed by core tracing/ftrace types (`trace_event_file`, `tracepoint`, `tracer`, `trace_probe_event`, `trace_kprobe`, `trace_uprobe`) and then ordinary kernel structs in the `t`-`v` range (`tty_*`, `uart_*`, `udp_*`, `unix_*`, `uprobe*`, `urb`/USB, `user_namespace`, `vas_*`, `vc_*`, `vdso_*`). Its purpose in a libbpf tool tree is to provide compile-time C layouts matching a specific PowerPC kernel BTF snapshot so BPF programs and user-space readers can access kernel fields safely by offset.

Important visible symbols:
- `trace_event_data_offsets_*` structs encode `__data_loc` string/blob offsets for tracepoint payloads; many are empty for fixed-layout events, while others expose named dynamic fields like `filename`, `cmnd`, `addr`, `name`, `program`.
- `trace_event_raw_*` structs are the actual tracepoint record layouts: fixed header `struct trace_entry ent`, concrete scalar fields, then `char __data[0]` flexible tails for variable data referenced by `__data_loc_*`.
- Core tracing infrastructure appears in `trace_event_fields`, `trace_event_functions`, `trace_event_file`, `trace_export`, `tracepoint`, `tracepoint_ext`, `tracer`, `tracer_flags`, `tracer_stat`, `trace_probe_event`, `trace_subsystem_dir`, `tracefs_fs_info`, and `tracefs_inode`.
- Subsystem-heavy event families in this slice include scheduler (`trace_event_raw_sched_*`), block I/O, ext4/jbd2, NFS/RPC/SVC/XPRT, XFS, DMA/IOMMU, networking/TCP/XDP, power/RTC, and memory management/vmscan/compaction.
- ABI-sensitive packed/flexible constructs are visible in USB descriptors, `update_props_workarea`, `usb_host_endpoint`, many `__attribute__((packed))` descriptor types, and multiple zero-length/flexible array tails.

Dependencies are broad and implicit: these layouts rely on types defined elsewhere in `vmlinux.h` such as `trace_entry`, `list_head`, `atomic_t`, `refcount_t`, `dev_t`, `ino_t`, `xfs_*`, `ext4_*`, `ktime_t`, `journal_t`, `sock`, `sk_buff`, `usb_device`, `device`, and PowerPC-specific types like `vdso_arch_data` and RTAS/VAS-related structs. Integration-wise, BCC/libbpf tools can cast raw tracepoint buffers to the matching `trace_event_raw_*` type, decode dynamic strings via the corresponding `trace_event_data_offsets_*`, and navigate tracing internals if probing ftrace/kprobe/uprobe state.

Risks and study notes:
- This is layout-only code; correctness depends entirely on kernel-version and architecture match. Any drift in BTF/kernel config can silently break offset assumptions.
- `__data_loc_*` fields are not direct pointers; readers must decode offset/length semantics from the trace record tail rather than dereference them.
- Many structs contain bitfields, explicit padding, `long: 64` anonymous holes, packed descriptors, or flexible arrays, all of which are easy to misread in BPF/C if copied manually.
- For study, treat this chunk as a schema catalog: first learn the generic tracepoint pattern (`trace_entry` + fixed fields + `__data_loc` + `__data[0]`), then examine subsystem-specific families such as `sched`, `ext4`, `rpc`, and `xfs`, which are richly represented here and likely important to libbpf tools.
