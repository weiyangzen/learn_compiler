## `sources/bpf-next/drivers/dma/xilinx/xilinx_dma.c`
Purpose: unified dmaengine driver for four Xilinx soft IP variants: AXI DMA, AXI VDMA, AXI CDMA, and AXI MCDMA. It maps their register layouts, builds HW descriptors, manages per-channel queues, services IRQs/tasklets, and exposes the dmaengine API plus DT-backed channel lookup.

Important symbols/configuration:
- Large register/bitfield block distinguishes common DMA regs from VDMA direct-mode and MCDMA channelized regs.
- `enum xdma_ip_type`, `struct xilinx_dma_config`, `struct xilinx_dma_device`, and `struct xilinx_dma_chan` are the core dispatch/config objects.
- Four HW descriptor structs mirror ABI-visible ring formats: `xilinx_vdma_desc_hw`, `xilinx_axidma_desc_hw`, `xilinx_aximcdma_desc_hw`, `xilinx_cdma_desc_hw`, all `__aligned(64)`.
- Per-transaction state lives in `struct xilinx_dma_tx_descriptor`; SG segment lifetime differs by IP: AXIDMA/MCDMA use preallocated coherent arrays, VDMA/CDMA use dma pools.
- DT properties directly alter runtime behavior: `xlnx,sg-length-width`, `xlnx,num-fstores`, `xlnx,flush-fsync`, `xlnx,addrwidth`, `xlnx,datawidth`, `xlnx,include-dre`, `xlnx,irq-delay`, `xlnx,genlock-mode`, `xlnx,enable-vert-flip`, `dma-channels`, and clock names.

Dependencies/integration:
- Uses Linux dmaengine core (`dma_cookie_*`, callbacks, residue reporting, `of_dma_controller_register`), device tree, clock framework, DMA pools/coherent allocators, and tasklets.
- Integrates as a platform driver with four `of_device_id` compatibles; `xilinx_dma_probe()` fills `dma_device` capabilities conditionally per IP type.
- Metadata support is wired only when AXI DMA is connected to AXI Stream IP via `DESC_METADATA_ENGINE`, exposing descriptor APP words through `xilinx_dma_metadata_ops`.

Risks:
- The file multiplexes four hardware models through shared lists and type switches, so maintenance risk is high when changing queueing or cleanup semantics.
- `append_desc_queue()` updates only the low 32 bits of `next_desc`; this is correct only if HW ignores/derives upper bits or descriptors are within reachable address space.
- Many state transitions depend on `chan->idle`, `chan->err`, and tasklet/IRQ ordering rather than explicit hardware polling on the hot path.
- Residue reporting is partial: VDMA/simple mode mostly reports zero, AXI DMA direct S2MM uses BTT register heuristics.
- Error recovery differs by IP and by `flush_on_fsync`; recoverable vs fatal status handling is easy to misread.

Study notes:
- Follow the lifecycle: `*_prep_*` builds segments, `xilinx_dma_tx_submit()` queues, `start_transfer` callback programs HW, IRQ handler moves active work to `done_list`, tasklet runs callbacks/freeing.
- The biggest structural split is SG vs simple mode, then IP-specific start/stop/descriptor layout differences.
- Probe path is worth tracing carefully because it assigns direction, IDs, offsets, IRQ index, and start/stop function pointers from DT compatibility.

## `sources/bpf-next/drivers/dma/xilinx/xilinx_dpdma.c`
Purpose: dmaengine driver for ZynqMP DPDMA, specialized for DisplayPort-style memory-to-device streaming with cyclic and repeated interleaved descriptors, multi-channel video grouping, and richer error/debug handling.

Important symbols/configuration:
- `struct xilinx_dpdma_hw_desc` defines the 256-byte-aligned descriptor ABI, including up to five payload page addresses plus CRC fields.
- `struct xilinx_dpdma_chan` layers `virt_dma_chan` with channel register base, pending/active descriptor slots, error tasklet, waitqueue for “no outstanding” drain, and `video_group`/`first_frame` flags.
- Interrupt space is split between normal ISR bits and extended EISR bits; helper masks group per-channel done/no-outstanding/error vs global errors.
- DebugFS hooks implement a small testcase framework (`DESCRIPTOR_DONE_INTR`) that counts descriptor-done IRQs for a selected channel.
- Capability surface is deliberately narrow: only `DMA_MEM_TO_DEV`, cyclic, interleaved, repeat, and load-EOT.

Dependencies/integration:
- Uses `virt-dma` heavily: descriptors are `virt_dma_desc`, queueing comes from `vchan_*`, completion uses `vchan_cookie_complete()` and cyclic callbacks.
- DT integration is minimal in this excerpt: the top-level compatible is `xlnx,zynqmp-dpdma`; channel lookup uses the numeric phandle arg directly as array index.
- Also depends on `dt-bindings/dma/xlnx-zynqmp-dpdma.h` for channel IDs, clock framework, debugfs, waitqueues, and tasklets.

Risks:
- The driver assumes cyclic/repeated streaming semantics; comments explicitly say completion of active descriptors is deferred to VSYNC replacement, not raw done IRQ.
- Grouped video channels only trigger when all selected video channels are ready; misconfiguration of `video_group` can stall launch.
- Error handling reschedules descriptors after pausing/disabling the channel, but repeated failures are only marked via `tx_desc->error` and dumped through debug logs.
- Stop/synchronize behavior depends on pause first, then no-outstanding IRQ or polling; misuse outside the documented terminate/sync order is undefined.
- Alignment requirements are strict: payload base must be 256-byte aligned, interleaved hsize is rounded to 128-bit line-size alignment.

Study notes:
- The key state machine is `desc.pending` versus `desc.active`, with VSYNC deciding when a pending descriptor becomes active.
- `xilinx_dpdma_chan_queue_transfer()` is the best entry point to understand trigger vs retrigger and video-group gating.
- Error flow is intentionally two-stage: top-half masks IRQs and schedules per-channel tasklets, bottom-half polls for drain then resets per-channel software state.

## `sources/bpf-next/drivers/dma/xilinx/zynqmp_dma.c`
Purpose: dmaengine memcpy driver for the ZynqMP/Versal2 DMA controller. It builds paired source/destination linked-list descriptors in coherent memory, manages a single channel, and supports runtime PM.

Important symbols/configuration:
- Register definitions cover IRQ registers, control/data/descriptor attributes, start pointers, byte counters, and controller enable.
- `struct zynqmp_dma_desc_ll` is the low-level descriptor ABI; each software descriptor owns a source LL entry and a destination LL entry.
- `struct zynqmp_dma_desc_sw` tracks simple memcpy request state plus child descriptors chained in `tx_list` when a transfer spans multiple HW descriptors.
- `struct zynqmp_dma_chan` owns descriptor pools/lists, DMA coherency flag, runtime state, burst lengths, and an optional IRQ register offset (`IRQ_REG_OFFSET`) for Versal Gen 2.
- DT/configurable pieces visible here: `xlnx,bus-width`, `dma-coherent`, compatible-specific IRQ offset, clocks `clk_main`/`clk_apb`.

Dependencies/integration:
- Integrates with dmaengine as `DMA_MEMCPY` only.
- Uses runtime PM aggressively: `alloc_chan_resources()` resumes the device, probe enables autosuspend, remove/suspend paths disable clocks.
- Uses `of_dma_controller_register()` but always exposes the single discovered channel through `of_zynqmp_dma_xlate()`.

Risks:
- Only one active channel is modeled; this file does not generalize to multiple child channels.
- Descriptor accounting is manual: `desc_free_cnt` is decremented before allocation and incremented when descriptors are returned; failures after partial allocation could be easy to mishandle.
- `device_terminate_all()` only masks interrupts and frees software-tracked descriptors; it does not explicitly stop hardware beyond that.
- Completion count is inferred from `IRQ_DST_ACCT`, and overflow/account-error paths need the separate overflow handler to clear accounting state.
- PM handling has a subtle fallback path when runtime PM is disabled; both manual and runtime resume/suspend paths must stay consistent.

Study notes:
- The data path is simple: `prep_memcpy()` slices by `ZYNQMP_DMA_MAX_TRANS_LEN`, links LL descriptors, `tx_submit()` links transactions together, `start_transfer()` moves pending to active and programs start pointers.
- The controller expects paired source/destination descriptors, so `desc_size` and coherent pool layout matter for any ABI change.
- `zynqmp_dma_init()` plus `zynqmp_dma_config()` explain controller programming defaults: SG mode, coherent/cache attributes, and burst lengths.

## `sources/bpf-next/drivers/dpll/Kconfig`
Purpose: build-time configuration entry point for the DPLL subsystem and its drivers.

Important symbols/configuration:
- `CONFIG_DPLL` is the base boolean that enables the subsystem.
- `CONFIG_DPLL_REFCNT_TRACKER` is an optional debug feature gated by `DEBUG_KERNEL && STACKTRACE_SUPPORT && DPLL`; it selects `REF_TRACKER`.
- It sources the vendor-specific subtree `drivers/dpll/zl3073x/Kconfig`.

Dependencies/integration:
- The refcount tracker option directly matches conditional code in `dpll_core.c` around `CONFIG_DPLL_REFCNT_TRACKER`.
- The menu structure makes DPLL a standalone driver family rather than a hidden library.

Risks:
- `CONFIG_DPLL` has no prompt here, so enablement likely comes transitively from elsewhere; readers should verify who selects it.
- Debug tracker adds stack-trace bookkeeping and debugfs exposure, which is useful for leaks/UAF analysis but adds overhead.

Study notes:
- This file is mainly relevant for understanding why ref-tracker code compiles in/out and where driver-specific DPLL implementations plug in.

## `sources/bpf-next/drivers/dpll/Makefile`
Purpose: build recipe for the DPLL subsystem objects and vendor subdirectory.

Important symbols/configuration:
- `obj-$(CONFIG_DPLL) += dpll.o`
- `dpll-y += dpll_core.o dpll_netlink.o dpll_nl.o`
- `obj-$(CONFIG_ZL3073X) += zl3073x/`

Dependencies/integration:
- The core subsystem is linked as a composite `dpll.o` module/object from three translation units.
- Vendor driver build is independent and conditional on its own Kconfig symbol.

Risks:
- None in logic, but it establishes that `dpll_core.c` is only one third of the subsystem surface; netlink behavior depends on sibling files not shown here.

Study notes:
- Use this to scope the visible code: the public registration/refcount model in `dpll_core.c` is paired with netlink plumbing in the other two objects.

## `sources/bpf-next/drivers/dpll/dpll_core.c`
Purpose: core in-kernel DPLL object model and registration layer. It owns DPLL devices/pins, cross-references between them, notifier delivery, refcount tracking, and exported APIs used by DPLL drivers and related subsystems.

Important symbols/configuration:
- Global containers: `dpll_device_xa`, `dpll_pin_xa`, `dpll_lock`, notifier chain, and `dpll_pin_idx_ida`.
- Internal registration objects (`dpll_device_registration`, `dpll_pin_registration`) decouple object lifetime from per-driver ops/priv registrations.
- Device/pin lifetime is explicit: `dpll_device_get/put`, `dpll_pin_get/put`, and internal `__dpll_*_hold/__put` with optional `ref_tracker`.
- Cross-links are represented as `struct dpll_pin_ref` in xarrays: device->pins, pin->dplls, pin->parents, pin->reference-sync peers.
- Registration APIs cover direct pin-on-dpll registration, pin-on-pin registration for mux hierarchies, firmware-node association, netdev pin assignment, and notifier registration.
- Creation/deletion/change notifications are delegated to netlink helpers like `dpll_device_create_ntf()`, `dpll_pin_create_ntf()`, and `__dpll_pin_change_ntf()`.

Dependencies/integration:
- Depends on xarray, ida, refcount, RCU, notifier, firmware node, netdevice RTNL, and the unseen `dpll_netlink.*` / `dpll_nl.h`.
- `register_dpll_notifier()` exposes a raw notifier chain for in-kernel listeners.
- Public object lookup includes `dpll_device_get_by_id()` and `fwnode_dpll_pin_find()`.

Risks:
- Reference and registration semantics are intricate: objects can exist unregistered, have multiple registrations, and hold cross-references that themselves carry tracker-backed refs.
- Notification ordering matters: unregister paths call delete notifications before internal unlinking; failed hierarchical registration unwinds with paired delete notifications.
- `dpll_pin_on_pin_unregister()` iterates `pin->dpll_refs` while unregistering from those same refs; correctness depends on xarray iteration semantics and internal removal order.
- Dynamic pin indices are remapped above `INT_MAX`; callers must not pass arbitrary large values.
- Netdev pin assignment uses RTNL and RCU pointer updates but does not itself take DPLL refs; lifetime safety depends on the broader object lifecycle rules.

Study notes:
- The most useful reading path is: allocation/get APIs, register/unregister APIs, then xarray ref helper pairs `dpll_xa_ref_pin_add/del` and `dpll_xa_ref_dpll_add/del`.
- Distinguish object existence from subsystem registration: xarray presence is not the same as the `DPLL_REGISTERED` mark.
- `CONFIG_DPLL_REFCNT_TRACKER` only augments diagnostics; the logical refcount model works without it.

## `sources/bpf-next/drivers/dpll/dpll_core.h`
Purpose: internal header for the DPLL core, defining the private object layouts and helper prototypes shared across DPLL core/netlink code.

Important symbols/configuration:
- `DPLL_REGISTERED` aliases `XA_MARK_1`, matching mark checks in `dpll_core.c`.
- `struct dpll_device` stores subsystem ID, driver-provided index, clock identity, module owner, pin refs, refcount, tracker directory, and registration list.
- `struct dpll_pin` stores subsystem ID, pin index, clock identity, optional fwnode, cross-reference xarrays, copied properties, refcount, tracker directory, and `rcu_head`.
- `struct dpll_pin_ref` is the generic cross-reference node used for both dpll and pin relationships.
- Exposes helper accessors for owner private data and ops lookup, lookup-by-ID, notifier entry points, and shared globals.

Dependencies/integration:
- Pulls in public UAPI-ish/kernel API from `<linux/dpll.h>`, ref tracking, xarray-backed netlink constants from `dpll_nl.h`, and list/refcount infrastructure.
- This is not a standalone public header; it clearly serves internal subsystem code.

Risks:
- Field ownership/lifetime is nontrivial because many pointers are protected by `dpll_lock` and some pin teardown is RCU-delayed.
- The header documents structure purpose but not locking rules beyond what the `.c` file enforces.

Study notes:
- Read this first to map object fields before diving into `dpll_core.c`; especially useful for understanding what each xarray in `dpll_pin` and `dpll_device` represents.
