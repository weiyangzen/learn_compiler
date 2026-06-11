# Research: sources/bpf-next/drivers/usb/gadget/function/uvc.h

Source group: `group-003419-01d006609f43`
Grouped report: `Docs/researches/groups/group-003419-01d006609f43_research.md`

## `sources/bpf-next/drivers/usb/gadget/function/uvc.h`
- Purpose: core internal definitions for the UVC gadget driver runtime.
- Key symbols: trace flags/macros for targeted debugging; `struct uvc_request` wraps a USB request, SG table, encoded UVC payload header, and last queued video buffer; `struct uvc_video` owns endpoint, workers, request queues, frame format/size/interval state, encode callback, payload tracking, and video queue; `struct uvc_device` binds V4L2 device state to the USB function plus descriptors, interrupt/control endpoint state, and function-connection tracking; `struct uvc_file_handle` extends `v4l2_fh`.
- Dependencies: USB composite, V4L2 core/device/filehandle APIs, waitqueues/completions, media queue code, and `uvc_queue.h`.
- Integration role: this is the internal bridge between V4L2 userspace-facing video nodes and USB UVC transport/descriptor state.
- Risks: multiple async domains coexist: workqueues, kthread worker, endpoint completions, V4L2 queueing, and function bind/unbind state. Descriptor pointers in `uvc_device.desc` are borrowed, not owned here. Payload-size bookkeeping and request queue transitions must stay consistent with `encode()`.
- Study notes: the runtime separates “all allocated requests” (`ureqs`) from “free” and “ready” request lists, which suggests a pump model where encoding and endpoint submission are decoupled. The `enum uvc_state` is intentionally simple, with finer-grained connection handling in the surrounding flags and wait queues.
