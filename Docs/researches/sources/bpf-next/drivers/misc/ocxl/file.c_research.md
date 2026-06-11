# Research: sources/bpf-next/drivers/misc/ocxl/file.c

Source group: `group-002308-daba3d22370e`
Grouped report: `Docs/researches/groups/group-002308-daba3d22370e_research.md`

## `sources/bpf-next/drivers/misc/ocxl/file.c`
- Purpose: character-device/userspace interface for OCXL AFUs, including context creation, attach, IRQ allocation/binding, mmap, poll/read event delivery, and device registration under `/dev/ocxl/`.
- Important symbols: minor allocator via `idr`, AFU file ops `ocxl_afu_fops`, ioctl handlers for attach/IRQ/metadata/features/P9 wait, eventfd-backed IRQ callback, event read path for XSL faults, `ocxl_file_register_afu()` / `ocxl_file_unregister_afu()`.
- Dependencies: VFS, cdev/class/device model, eventfd, poll, UAPI `misc/ocxl.h`, PPC-specific register/thread-ID helpers, OCXL context APIs.
- Integration role: each AFU gets a visible character device; opening allocates a fresh `ocxl_context`; ioctls attach the context and manage interrupts; mmap exposes per-process MMIO and IRQ trigger pages; poll/read expose asynchronous fault events.
- Event model: only XSL fault errors are surfaced in this subset, packed as `ocxl_kernel_event_header` plus `ocxl_kernel_event_xsl_fault_error`.
- Risks: ioctl compatibility relies on shared struct layouts; `afu_release()` ignores the return code except for skipping free on `-EBUSY`; the device naming scheme includes AFU name, PCI dev name, and AFU index, so malformed AFU names from config would leak into devnode naming if upstream validation failed.
- Study notes: this file is the user ABI layer for the OCXL subset; read it after `context.c` and `afu_irq.c` to understand how kernel resources surface to applications.
