# Research: sources/bpf-next/drivers/usb/gadget/function/f_fs.c

Source group: `group-003415-9878d97e1fef`
Grouped report: `Docs/researches/groups/group-003415-9878d97e1fef_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/f_fs.c`

Purpose: implements FunctionFS, a user space facing USB gadget function that exposes a mounted pseudo-filesystem (`functionfs`) where `ep0` is used to push descriptors/strings and later exchange control events, and per-endpoint files handle data I/O once the function is active.

- Important symbols and state:
  - `struct ffs_data` is the core lifetime/state object: mount state (`FFS_READ_DESCRIPTORS`, `FFS_READ_STRINGS`, `FFS_ACTIVE`, `FFS_CLOSING`, `FFS_DEACTIVATED`), descriptor/string storage, event queues, endpoint file array, gadget binding, and reference counting.
  - `struct ffs_function` is the USB composite-facing wrapper: endpoint array, reverse maps, interface number remap table, current alt settings, and embedded `usb_function`.
  - `struct ffs_epfile` backs endpoint file nodes and owns endpoint mutexing, buffered partial-read state, and DMA-BUF attachment tracking.
  - `ffs_ep0_{read,write,poll,ioctl}` implement the ep0 control plane. Early writes parse descriptors/strings; later reads/writes exchange setup packets and payloads with userspace.
  - `ffs_epfile_io()` is the main synchronous/AIO data path for non-control endpoints, including SG support, request queueing, interruptible waits, and partial-read buffering.
  - DMA-BUF support is first-class: `ffs_dmabuf_attach/detach/transfer`, `ffs_dmabuf_priv`, and `ffs_dma_fence` integrate USB endpoint transfers with `dma_buf`, `dma_resv`, and `dma_fence`.
  - Descriptor parsing/building is split into validation (`ffs_do_descs`, `ffs_do_os_descs`, `__ffs_data_got_descs`, `__ffs_data_got_strings`) and later rebinding/rewriting (`__ffs_func_bind_do_descs`, `__ffs_func_bind_do_nums`, `__ffs_func_bind_do_os_desc`).

- Dependencies and integration role:
  - Depends heavily on USB composite gadget APIs, VFS/superblock APIs, configfs plumbing, eventfd, AIO/workqueues, and DMA-BUF reservation/fence APIs.
  - Mount path: `ffs_fs_get_tree()` allocates/acquires an `ffs_data`, mounts a nodev filesystem, and creates only `ep0`; userspace then writes descriptors/strings, which triggers `ffs_epfiles_create()` and `ffs_ready()`.
  - USB function path: `DECLARE_USB_FUNCTION_INIT(ffs, ...)` registers the function instance/factory. Binding allocates string IDs, autoconfigures endpoints, rewrites descriptor contents, and emits `FUNCTIONFS_*` events back to userspace.
  - Device discovery/lifecycle is mediated by global `ffs_devices` plus `ffs_lock`; configfs and legacy gadget paths share the same backend.

- Risks:
  - Concurrency is intricate: `setup_state`, `opened`, `read_buffer`, `epfile->ep`, DMABUF request pointers, and reset/unbind paths all cross mutex/spinlock/workqueue boundaries.
  - Descriptor handling is strict and stateful; mismatched endpoint/interface layouts across FS/HS/SS or malformed OS descriptors fail activation.
  - OUT read alignment handling can over-read into an internal aligned buffer; AIO may drop excess data and only logs a warning.
  - Several cleanup paths rely on ordering assumptions (`drain_workqueue`, `cancel_work_sync`, endpoint disable/dequeue, refcounts). This file deserves race-focused study before modification.

- Study notes:
  - Best read order is: mount/init (`ffs_fs_*`) -> descriptor ingestion (`__ffs_data_got_*`) -> USB bind (`functionfs_bind`, `_ffs_func_bind`) -> endpoint enable/disable (`ffs_func_set_alt`, `ffs_func_eps_*`) -> ep0/event handling -> endpoint I/O -> DMA-BUF path.
