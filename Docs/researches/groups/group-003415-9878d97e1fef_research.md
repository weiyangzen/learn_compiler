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

## `sources/bpf-next/drivers/usb/gadget/function/f_hid.c`

Purpose: implements a USB HID gadget function with a userspace character device interface (`hidg*`). Userspace can send input reports to the host, receive output reports either via interrupt OUT or `SET_REPORT`, and participate in `GET_REPORT` handling.

- Important symbols and configuration:
  - `struct f_hidg` is the per-function runtime object: HID descriptor config, endpoint pointers, char-device state, read/write queues, pending requests, GET_REPORT workqueue, and cached report list.
  - Two receive modes exist:
    - `use_out_ep=true`: host output arrives on an interrupt OUT endpoint and userspace reads via `f_hidg_intout_read()`.
    - `use_out_ep=false`: host output arrives via control `SET_REPORT` and userspace reads via `f_hidg_ssreport_read()`.
  - `f_hidg_write()` sends userspace reports to the host through the IN interrupt endpoint, serializing with `write_pending`.
  - `hidg_setup()` handles HID class requests: `GET_REPORT`, `GET_PROTOCOL`, `GET_IDLE`, `SET_REPORT`, `SET_PROTOCOL`, `SET_IDLE`, plus HID/report descriptor fetches.
  - `get_report_workqueue_handler()` implements delayed `GET_REPORT` servicing: it first checks cached reports, otherwise wakes userspace and waits up to `GET_REPORT_TIMEOUT_MS`.
  - Configfs attributes (`subclass`, `protocol`, `no_out_endpoint`, `report_length`, `interval`, `report_desc`, `dev`) configure instances before bind.

- Dependencies and integration role:
  - Depends on USB composite/HID APIs, cdev/class/IDA infrastructure, waitqueues/workqueues, and `uapi/linux/usb/g_hid.h`.
  - `hidg_alloc_inst()` obtains a minor and ensures global HID gadget character-device registration through `ghid_setup()`.
  - `hidg_bind()` allocates `ep0` request state for GET_REPORT, gets interface/string IDs, autoconfigures endpoints, patches speed descriptors, assigns them to the function, creates the workqueue, and publishes the char device.
  - `DECLARE_USB_FUNCTION_INIT(hid, ...)` exposes this as a configfs/composite USB function.

- Risks:
  - Descriptor templates (`hidg_interface_desc`, endpoint descriptors, `hidg_desc`) are file-global mutable statics rewritten in `hidg_bind()`. Multiple HID instances binding concurrently could overwrite shared descriptor state.
  - GET_REPORT behavior is subtle: stale cached reports can be reused after timeout; userspace responsiveness affects control transfer behavior.
  - Lifetime synchronization around `get_req`, `write_pending`, `disabled`, and endpoint disable paths is delicate.
  - `report_list` persists report entries by report ID and is only appended/updated here; readers should check upper-layer expectations around memory growth and teardown.

- Study notes:
  - Trace by use case:
    - host reads interrupt IN report: userspace `write()` -> `f_hidg_write()` -> `usb_ep_queue()`.
    - host sends output report: interrupt OUT completion or `SET_REPORT` -> userspace `read()`.
    - host asks `GET_REPORT`: `hidg_setup()` stores request metadata -> workqueue -> optional ioctl/userspace response -> ep0 reply.
  - Configfs mutability is blocked once `opts->refcnt` is nonzero, so most runtime behavior is fixed at bind time.

## `sources/bpf-next/drivers/usb/gadget/function/f_loopback.c`

Purpose: implements a simple USB bulk loopback test function. Data written by the host to the OUT endpoint is immediately requeued back to the host on the IN endpoint using the same backing buffer.

- Important symbols and configuration:
  - `struct f_loopback` stores the embedded `usb_function`, IN/OUT bulk endpoints, queue depth `qlen`, and per-request buffer size `buflen`.
  - Static FS/HS/SS descriptor tables describe a vendor-specific interface with one bulk IN and one bulk OUT endpoint.
  - `loopback_bind()` allocates interface/string IDs, autoconfigures both endpoints, mirrors assigned endpoint addresses into HS/SS descriptors, and assigns descriptor sets.
  - `alloc_requests()` preallocates `qlen` request pairs. Each OUT request owns the data buffer; the paired IN request points at the same buffer via `in_req->buf = out_req->buf`, and the two requests reference each other through `context`.
  - `loopback_complete()` flips completed traffic between OUT and IN: OUT completion queues the paired IN request with the actual byte count; IN completion requeues the paired OUT request to receive the next host transfer.
  - Configfs attributes `qlen` and `bulk_buflen` come from `struct f_lb_opts` and control queue depth and memory footprint.

- Dependencies and integration role:
  - Depends on USB composite APIs and helper routines from `func_utils.h`; option defaults come from `g_zero.h`.
  - `DECLARE_USB_FUNCTION(Loopback, ...)` plus `lb_modinit/lb_modexit` registers this function with the gadget framework.
  - This is a test/utility function rather than a protocol-specific gadget; its main integration role is stressing queueing and endpoint behavior.

- Risks:
  - Descriptor objects are shared mutable statics and are patched during bind, so parallel binds of multiple loopback instances could race on descriptor contents.
  - Configfs setters do not bound `qlen` or `bulk_buflen`, so misconfiguration can drive large allocations or deep request queues.
  - The driver intentionally does not keep a full explicit registry of submitted requests; comments note it relies on controller cleanup during disconnect/disable.
  - Request-pair ownership is compact but easy to break: `context` cross-links and buffer aliasing mean changes to request lifecycle need careful audit.

- Study notes:
  - Core control flow is short: `bind` -> `set_alt` -> `enable_loopback()` -> `alloc_requests()` -> repeated `loopback_complete()` ping-pong.
  - The most important invariant is that OUT requests own buffers and IN requests borrow them for the return path.
