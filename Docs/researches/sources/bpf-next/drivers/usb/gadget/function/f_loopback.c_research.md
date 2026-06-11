# Research: sources/bpf-next/drivers/usb/gadget/function/f_loopback.c

Source group: `group-003415-9878d97e1fef`
Grouped report: `Docs/researches/groups/group-003415-9878d97e1fef_research.md`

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
