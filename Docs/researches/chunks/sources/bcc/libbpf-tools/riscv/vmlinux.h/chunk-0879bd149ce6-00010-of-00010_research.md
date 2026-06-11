## sources/bcc/libbpf-tools/riscv/vmlinux.h

This chunk is the tail of a generated `vmlinux.h` for RISC-V: a BTF-derived kernel type catalog used by libbpf-style BPF programs for CO-RE field access and kfunc declarations. It is not hand-written logic; its value is in exact type layouts, enum/function-pointer signatures, packed structs, and symbol prototypes that let BPF code compile against kernel internals.

Important visible symbol groups:
- Userspace/kernel ABI structs: `usbdevfs_*`, `virtio_*_config`, `virtio_net_hdr*`, `virtio_scsi_*`, `watchdog_*`, `xattr_*`, `xfrm_*`, `xhci_*`, `z_stream_s`.
- Core kernel object layouts relevant to tracing: `user_namespace`, `vm_area_struct`, `vm_fault`, `virtio_device`, `virtqueue`, `vring_*`, `workqueue_struct`, `worker_pool`, `xdp_*`, `xsk_buff_pool`, `xfrm_state`, `xhci_hcd`.
- Massive callback typedef surface: `btf_bpf_*` helpers, `btf_trace_*` tracepoint callback signatures, subsystem callback types (`pm_callback_t`, `task_work_func_t`, `writepage_t`, etc.).
- BPF kfunc declarations at the end, gated by `#ifndef BPF_NO_KFUNC_PROTOTYPES`, with `__weak __ksym` and some `__bpf_fastcall` annotations. `#ifndef BPF_NO_PRESERVE_ACCESS_INDEX` / `#pragma clang attribute pop` shows this file participates in CO-RE preserve-access-index handling.

Dependencies and integration role:
- Depends on many kernel primitive types and forward declarations defined earlier in the same generated header (`struct task_struct`, `struct sock`, `__le*`, `__virtio*`, `spinlock_t`, `list_head`, etc.).
- Integrates BPF tooling with kernel subsystems by exposing exact layouts for memory reads and exact function signatures for typed kfunc calls.
- The visible tail is especially relevant for networking/storage/USB/virtio/XDP/XFRM/XHCI tracing, plus newer typed BPF helper and tracepoint surfaces.

Risks:
- Extremely version-sensitive: field order, padding, flexible arrays (`[0]`), `__attribute__((packed))`, and anonymous unions/bitfields must match the target kernel BTF.
- Arch-specific generation matters: this is `riscv/vmlinux.h`, so using it for another architecture can break layout assumptions.
- Driver-private structs such as `virtnet_info`, `xhci_hcd`, `virtio_crypto`, `vsc8531_private` are especially brittle across kernel releases.
- Kfunc declarations being present here does not guarantee runtime availability or verifier acceptance on a given kernel/config.
- Many typedefs are tracepoint or callback signatures only; they are metadata, not callable entry points from arbitrary BPF code.

Study notes:
- Treat this file as schema, not behavior.
- For BPF work, prioritize stable kernel-core types (`vm_area_struct`, `virtio_device`, `virtqueue`, `xdp_frame`, `xfrm_state`) over driver-private internals unless the target program is tightly kernel-version-pinned.
- Pay attention to the end guards/macros: `BPF_NO_KFUNC_PROTOTYPES` controls whether typed kfunc prototypes are emitted, and preserve-access-index handling is explicitly unwound at file end.
- The final kfunc block is the highest-signal part for feature capability discovery: it shows which typed kernel entry points the generated header expects BPF programs to reference.
