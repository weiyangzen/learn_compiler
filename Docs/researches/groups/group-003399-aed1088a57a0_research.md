## `sources/bpf-next/drivers/usb/cdns3/cdns3-trace.h`
- Purpose: tracepoint definition header for the older `cdns3` USB gadget/device controller path. It builds a rich ftrace surface for endpoint state, TRBs, rings, control requests, IRQ decoding, and request lifecycle.
- Important symbols/config: `TRACE_SYSTEM cdns3`, `CDNS3_MSG_MAX`, many `TRACE_EVENT`/`DECLARE_EVENT_CLASS`/`DEFINE_EVENT` blocks. Reused event classes cover doorbells, USB IRQs, EP IRQs, control requests, request objects, aligned buffers, TRBs, ring dumps, endpoint state, and request-handled accounting.
- Dependencies: Linux trace infrastructure (`linux/tracepoint.h`, `trace/define_trace.h`), USB request/control helpers (`linux/usb/ch9.h`, `usb_decode_ctrl()`), local Cadence helpers from `core.h`, `cdns3-gadget.h`, `cdns3-debug.h`, and MMIO reads via `readl()`.
- Integration role: consumed by runtime `trace_cdns3_*` calls elsewhere; the `TRACE_INCLUDE_PATH`/`TRACE_INCLUDE_FILE` tail is required so the trace generator can instantiate definitions correctly.
- Risks: debug formatting reads live registers in trace fast paths, exposes request/TRB pointers in logs, and depends on fixed-size decode buffers. `__get_buf(CDNS3_MSG_MAX)` consumers rely on helper decoders not overrunning/truncating unexpectedly.
- Study notes: the event taxonomy mirrors the controller model well. For behavior tracing, the most useful anchors are `cdns3_ctrl_req`, `cdns3_ep_queue`/`giveback`, `cdns3_prepare_trb`/`complete_trb`, `cdns3_ring`, and IRQ decode events.

## `sources/bpf-next/drivers/usb/cdns3/cdnsp-debug.h`
- Purpose: string/decoder helpers for the newer `cdnsp` controller. It converts TRB types, completion codes, slot/port/endpoint contexts, and `PORTSC` state into readable diagnostics.
- Important symbols/config: `cdnsp_trb_comp_code_string()`, `cdnsp_trb_type_string()`, `cdnsp_ring_type_string()`, `cdnsp_decode_trb()`, `cdnsp_decode_slot_context()`, `cdnsp_decode_portsc()`, `cdnsp_decode_ep_context()`.
- Dependencies: dense use of TRB/context macros and enums from `cdnsp-gadget.h`; kernel formatting helpers like `scnprintf()`/`sprintf()`; register bit definitions for slot, port, endpoint, and transfer state.
- Integration role: supports tracing and ad hoc debug output, especially for event/ring inspection where raw dwords need semantic decoding.
- Risks: `cdnsp_decode_slot_context()` returns a pointer to a static buffer, so callers must treat it as non-reentrant and overwrite-prone. It also uses `sprintf()` instead of bounded `scnprintf()`. `cdnsp_decode_trb()` only warns on one truncation pattern (`ret == size - 1`), so silent shortening is still possible.
- Study notes: this header is effectively the textual schema for the controller ABI in this subtree. Reading it alongside `cdnsp-gadget.h` gives the quickest map from raw register/TRB bits to meaning.

## `sources/bpf-next/drivers/usb/cdns3/cdnsp-ep0.c`
- Purpose: control-endpoint state machine for standard and delegated setup requests. It drives EP0 stall/status handling, standard request dispatch, and setup-stage bookkeeping.
- Important symbols/config: `cdnsp_ep0_stall()`, `cdnsp_ep0_delegate_req()`, `cdnsp_ep0_set_config()`, `cdnsp_ep0_set_address()`, `cdnsp_status_stage()`, `cdnsp_ep0_handle_status()`, `cdnsp_ep0_handle_feature_*()`, `cdnsp_ep0_set_sel()`, `cdnsp_setup_analyze()`. State fields used heavily: `ep0_stage`, `three_stage_setup`, `ep0_expect_in`, `test_mode`, `may_wakeup`, `u1_allowed`, `u2_allowed`.
- Dependencies: USB chapter-9 request constants, gadget core state (`usb_gadget_set_state()`), controller helpers such as `cdnsp_halt_endpoint()`, `cdnsp_setup_device()`, `cdnsp_reset_device()`, `cdnsp_ep_enqueue()`, and trace hooks from `cdnsp-trace.h`.
- Integration role: called from ring/event handling when a setup TRB arrives. Standard requests are handled locally; class/vendor/interface-specific requests are delegated to `gadget_driver->setup()` with the device spinlock dropped.
- Risks: lock drop/reacquire around `gadget_driver->setup()` means state can change mid-request. Endpoint lookup from `wIndex` assumes valid addressing. Feature handling mixes boolean flags and `may_wakeup` as a counter for interface suspend semantics. Stall behavior differs between two-stage and three-stage setup, so EP0 bugs can be subtle.
- Study notes: start from `cdnsp_setup_analyze()`. It resets EP0 software/hardware state, clears stale pending requests, derives transfer direction from `wLength`/`USB_DIR_IN`, then routes into `cdnsp_ep0_std_request()` or driver delegation.

## `sources/bpf-next/drivers/usb/cdns3/cdnsp-gadget.c`
- Purpose: main gadget-side controller runtime: controller start/stop/reset, endpoint enable/disable, request queue/dequeue, slot/device setup, wakeup/pullup, and UDC registration lifecycle.
- Important symbols/config: controller lifecycle (`cdnsp_halt()`, `cdnsp_reset()`, `cdnsp_start()`, `cdnsp_run()`, `cdnsp_stop()`), endpoint ops (`cdnsp_gadget_ep_enable/disable/queue/dequeue/set_halt/set_wedge`), command completion wait (`cdnsp_wait_for_cmd_compl()`), device management (`cdnsp_enable_slot()`, `cdnsp_disable_slot()`, `cdnsp_setup_device()`, `cdnsp_reset_device()`), and gadget registration (`cdnsp_gadget_init()` via role driver setup).
- Dependencies: Linux gadget core, DMA mapping, MMIO poll helpers, Cadence DRD/core glue (`core.h`, `drd.h`, `gadget-export.h`), memory/ring helpers from other `cdnsp-*` units, and many register/TRB macros from `cdnsp-gadget.h`.
- Integration role: central bridge between Linux UDC/gadget APIs and the hardware-facing ring/command machinery. It owns `usb_ep_ops`, `usb_gadget_ops`, startup sequencing, and port/slot policy.
- Risks: heavy reliance on controller state bits and command/event ordering. `cdnsp_wait_for_cmd_compl()` scans the event ring manually and can fail if completion ordering assumptions break. Endpoint disable path stops endpoints, drains pending requests, invalidates queued events, and reconfigures contexts; any mismatch there risks stuck rings or stale completions. Hardware-specific “chicken bits” and APB timeout overrides are platform-sensitive.
- Study notes: useful top-down reading order is `__cdnsp_gadget_init()` -> `cdnsp_gen_setup()` -> `cdnsp_mem_init()` -> endpoint init -> `cdnsp_run()`. For runtime I/O flow, follow `usb_ep_ops.queue` into `cdnsp_ep_enqueue()` and then into ring queuing in `cdnsp-ring.c`.

## `sources/bpf-next/drivers/usb/cdns3/cdnsp-gadget.h`
- Purpose: core ABI header for the `cdnsp` gadget driver. It defines controller registers, TRB formats, endpoint/slot/context layouts, ring/segment/request/device structures, constants, flags, and cross-file function prototypes.
- Important symbols/config: register structs (`cdnsp_cap_regs`, `cdnsp_op_regs`, `cdnsp_port_regs`, `cdnsp_intr_reg`, `cdnsp_run_regs`), context structs (`cdnsp_slot_ctx`, `cdnsp_ep_ctx`, `cdnsp_input_control_ctx`), ring/TRB structs (`cdnsp_ring`, `cdnsp_segment`, `cdnsp_td`, `union cdnsp_trb`), endpoint/device structs (`cdnsp_ep`, `cdnsp_device`), and dense bitfield macros for `PORTSC`, command/status, stream IDs, TRB fields/types, completion codes, and controller state.
- Dependencies: Linux USB gadget and IRQ headers, IO helpers, and any source file implementing the declared memory/ring/controller helpers.
- Integration role: shared contract for nearly every file in this subset. It is both the software object model and the hardware MMIO/TRB ABI description.
- Risks: this file encodes many hardware semantics in macros; mistakes in bit definitions would corrupt controller behavior everywhere. There are a few naming/typo hazards (`EP_DIS_IN_RROGRESS`) and mixed software/hardware endpoint state concepts (`ep_state` flags vs endpoint context state bits). It also exposes packed register layouts that must stay aligned with hardware.
- Study notes: this is the anchor file for the subset. Read `struct cdnsp_device`, `struct cdnsp_ep`, `struct cdnsp_ring`, and the TRB/endpoint-state macros first; most other files are implementations over these definitions.

## `sources/bpf-next/drivers/usb/cdns3/cdnsp-mem.c`
- Purpose: allocates and tears down controller memory structures: rings, segments, stream context arrays, device/input/output contexts, ERST, and port discovery from extended capabilities.
- Important symbols/config: segment/ring helpers (`cdnsp_segment_alloc()`, `cdnsp_link_segments()`, `cdnsp_ring_alloc()`, `cdnsp_ring_expansion()`), stream mapping (`cdnsp_alloc_stream_info()`, radix-tree segment mapping), context accessors (`cdnsp_get_input_control_ctx()`, `cdnsp_get_slot_ctx()`, `cdnsp_get_ep_ctx()`), endpoint setup (`cdnsp_endpoint_init()`), and global init/cleanup (`cdnsp_mem_init()`, `cdnsp_mem_cleanup()`).
- Dependencies: DMA pools/coherent allocation, radix tree APIs, USB endpoint descriptor helpers, and controller metadata from `cdnsp-gadget.h`.
- Integration role: provides the backing memory and address mapping that command and transfer logic assume. It also discovers USB2/USB3 port register blocks from extended caps and prepares the private device context for slot/addressing commands.
- Risks: stream support depends on radix-tree address mapping from TRB DMA to ring; any mismatch breaks event-to-stream resolution. Bounce-buffer alignment logic is optimized but tricky, especially around segment boundaries and IN/OUT DMA directions. Cleanup paths must unwind partially initialized rings/contexts correctly.
- Study notes: two key themes are visible here: the xHCI-like ring topology, and Cadence-specific port/capability discovery. `cdnsp_endpoint_init()` is the best single function for understanding how endpoint descriptors become hardware endpoint contexts.

## `sources/bpf-next/drivers/usb/cdns3/cdnsp-pci.c`
- Purpose: PCI glue that assembles Cadence multi-function PCI resources into a shared `struct cdns`, then hands off to generic Cadence DRD/gadget initialization.
- Important symbols/config: BAR/function constants, `CHICKEN_APB_TIMEOUT_VALUE`, `cdnsp_get_second_fun()`, `cdnsp_pci_probe()`, `cdnsp_pci_remove()`, PM hooks, and the PCI ID table/driver registration.
- Dependencies: PCI core, platform resource management, Cadence core glue (`core.h`, `gadget-export.h`), and the shared `struct cdns` object populated across two PCI functions.
- Integration role: maps device MMIO/IRQ resources, pairs function 0 and function 1, sets `override_apb_timeout`, assigns `gadget_init = cdnsp_gadget_init`, then calls the higher-level `cdns_init()` once both halves are present.
- Risks: the two-function ownership model is subtle. Probe/remove behavior depends on whether the peer PCI function is already enabled, and shared allocation/freeing of `struct cdns` must stay balanced. BAR numbering differs by function role, so mistakes here would break MMIO routing.
- Study notes: this file is thin but important for platform assumptions. The APB timeout override links directly to the controller workaround used later in `cdnsp_gadget.c`.

## `sources/bpf-next/drivers/usb/cdns3/cdnsp-ring.c`
- Purpose: transfer/event/command ring engine. It owns TRB enqueue/dequeue mechanics, request TD construction, event handling, endpoint stop/reset dequeue logic, and interrupt processing.
- Important symbols/config: low-level ring ops (`cdnsp_inc_deq()`, `cdnsp_inc_enq()`, `cdnsp_prepare_ring()`, `cdnsp_queue_trb()`), transfer queueing (`cdnsp_queue_bulk_tx()`, `cdnsp_queue_ctrl_tx()`, `cdnsp_queue_isoc_tx()`), cancellation/dequeue (`cdnsp_find_new_dequeue_state()`, `cdnsp_td_to_noop()`, `cdnsp_remove_request()`), event handling (`cdnsp_handle_event()`, `cdnsp_handle_tx_event()`, `cdnsp_handle_port_status()`), IRQ handlers, and command builders (`cdnsp_queue_*` functions).
- Dependencies: almost every hardware/data-structure definition from `cdnsp-gadget.h`, trace hooks, DMA/SG helpers, and controller helpers like `cdnsp_wait_for_cmd_compl()`.
- Integration role: this is the controller execution core. Gadget requests are turned into TRBs here; hardware completions are decoded back into request completion, link-state changes, resets, and slot/device transitions.
- Risks: highest-complexity file in the subset. It mixes hardware cycle-bit rules, segmented ring traversal, doorbell throttling for streams, EP0 special cases, bounce buffers, stop/dequeue races, and port-change handling inside interrupt context. Bugs here are likely to manifest as hangs, stale TDs, wrong actual lengths, or controller desynchronization.
- Study notes: read in layers: ring mechanics first, then TRB building for bulk/control/isoch, then event consumption, then command queuing. The comments are unusually valuable and closely track the implementation.

## `sources/bpf-next/drivers/usb/cdns3/cdnsp-trace.c`
- Purpose: tracepoint instantiation unit for the `cdnsp` trace definitions.
- Important symbols/config: `#define CREATE_TRACE_POINTS` followed by inclusion of `cdnsp-trace.h`.
- Dependencies: the companion trace header must provide the trace event declarations and `TRACE_INCLUDE_*` metadata.
- Integration role: required one-time compilation unit so the tracepoint definitions are emitted instead of only declared.
- Risks: minimal logic here; the main risk is build/link correctness if multiple compilation units define `CREATE_TRACE_POINTS` for the same trace header.
- Study notes: this file is only meaningful together with `cdnsp-trace.h`; by itself it signals that tracing is compiled as a standard Linux tracepoint provider.
