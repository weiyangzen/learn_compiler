## `sources/bpf-next/drivers/usb/c67x00/c67x00-sched.c`
- Purpose: host-side transfer scheduler for Cypress C67X00. It owns URB enqueue/dequeue, per-endpoint queues, TD construction, frame budgeting, hardware submission, and completion/giveback.
- Important symbols:
  - `struct c67x00_ep_data`: per-endpoint queue state plus `next_frame` for INT/ISOC pacing.
  - `struct c67x00_td`: mixed HW/SW TD object; HW fields are little-endian and mirror device memory layout.
  - `struct c67x00_urb_priv`: per-URB scheduler metadata, including port, ISOC packet index, endpoint binding.
  - Control stages are encoded in `urb->interval` and `td->privdata` via `SETUP_STAGE/DATA_STAGE/STATUS_STAGE`.
  - Frame helpers `frame_add`, `frame_after`, `frame_after_eq` implement 11-bit frame wraparound using `HOST_FRAME_MASK`.
- Dependencies/configuration:
  - Uses low-level HPI/host helpers from `c67x00.h` / `c67x00-hcd.h`: frame read, TD pointer management, device memory read/write, SOF/EOP enable/disable.
  - Uses Linux USB HCD APIs (`usb_hcd_link_urb_to_ep`, `usb_hcd_giveback_urb`, toggle helpers, pipe decoding).
  - Scheduler work runs on `system_highpri_wq`.
- Integration role:
  - `c67x00_urb_enqueue()` allocates `urb->hcpriv`, attaches to endpoint queue, initializes control/ISOC state, and kicks scheduling.
  - `c67x00_fill_frame()` rebuilds the device TD list each frame in priority order: ISOC, INT, CONTROL, BULK.
  - `c67x00_send_frame()` DMA-writes TDs and buffers into controller memory and arms `current_td`.
  - `c67x00_check_td_list()` parses finished TDs back from device memory, updates toggles, completes URBs, and handles short packets/errors.
  - `c67x00_do_work()` is the scheduler state machine: wait for current frame done, reap TDs, optionally build/send next frame, disable SOF/EOP when idle.
- Risks:
  - Control-stage state piggybacks on `urb->interval`, which is non-obvious and easy to misuse.
  - `c67x00_release_urb()` linearly scans all TDs to detach an URB; comment already notes scaling concerns.
  - `c67x00_ep_data_alloc()` list insertion looks suspicious: new endpoint is `list_add()`ed before an ordered insert path that checks `list_empty(&ep_data->node)`, which will then be false.
  - `c67x00_clear_pipe()` mutates the TD list while callers also iterate it; code compensates manually, so list integrity is a sensitive area.
  - Several `-EMSGSIZE` returns mean “frame/buffer budget exhausted”, not a protocol error.
- Study notes:
  - Trace the lifecycle `urb_enqueue` -> `*_add_*_urb` -> `create_td` -> `send_frame` -> `parse_td` -> `handle_*` -> `giveback`.
  - Toggle handling is central: `SEQ_SEL`, `td_sequence_ok()`, and post-completion `usb_settoggle()` are there to recover from in-flight dequeues and short packets.
  - ISOC differs materially: one TD per packet/frame slot, per-packet status in `iso_frame_desc[]`, completion only after the last packet.

## `sources/bpf-next/drivers/usb/c67x00/c67x00.h`
- Purpose: common C67X00 register map, bit definitions, memory layout, shared device/SIE/HPI structs, and low-level function prototypes.
- Important symbols/configuration:
  - Register address macros split by SIE index, e.g. `USB_CTL_REG(x)`, `HOST_CTL_REG(x)`, `HOST_FRAME_REG(x)`.
  - Host control bits used by scheduler: `PREAMBLE_EN`, `SEQ_SEL`, `ISO_EN`, `ARM_EN`.
  - Shared memory layout constants: `CY_HCD_BUF_ADDR`, `SIE_TD_SIZE`, `SIE_TD_BUF_SIZE`, `SIE_TD_OFFSET()`, `SIE_BUF_OFFSET()`.
  - Core structs:
    - `struct c67x00_sie`: per-serial-interface-engine state and IRQ hook.
    - `struct c67x00_hpi`: HPI MMIO base, stride, lock, local control processor state.
    - `struct c67x00_device`: top-level instance containing HPI, two SIEs, platform metadata.
- Dependencies:
  - Pulls in Linux synchronization primitives and platform-device support.
  - Declares the low-level host/device/HPI operations that higher layers in the driver call.
- Integration role:
  - This header is the ABI contract between scheduling/core logic and the low-level register access layer.
  - Memory constants directly constrain TD/buffer packing in `c67x00-sched.c`.
- Risks:
  - Many macros are mode- or SIE-dependent; mixing host/device register families would be easy.
  - Shared-memory base/size constants are hard requirements for any TD builder; overruns would corrupt on-chip RAM.
- Study notes:
  - Read this alongside scheduler code to decode `ctrl_reg`, frame masking, and HPI memory accesses.
  - `C67X00_SIES` and `C67X00_PORTS` show the chip exposes two logical engines and two ports.

## `sources/bpf-next/drivers/usb/cdns3/Kconfig`
- Purpose: Kconfig surface for Cadence USB controller families: `cdns3` (USBSS/USB3 DRD) and `cdnsp` (CDNSP PCI DRD).
- Important symbols/configuration:
  - `USB_CDNS_SUPPORT`: umbrella feature; depends on USB support and DMA, selects `USB_ROLE_SWITCH`.
  - `USB_CDNS3`: main Cadence USB3 DRD core.
  - Feature splits under `USB_CDNS3`: `USB_CDNS3_GADGET`, `USB_CDNS3_HOST`.
  - Platform wrappers: `USB_CDNS3_PCI_WRAP`, `USB_CDNS3_TI`, `USB_CDNS3_IMX`, `USB_CDNS3_STARFIVE`.
  - Separate PCI CDNSP stack: `USB_CDNSP_PCI`, with `USB_CDNSP_GADGET` and `USB_CDNSP_HOST`.
- Dependencies:
  - Host pieces depend on built-in or module `USB`; gadget pieces depend on matching `USB_GADGET`.
  - Several wrappers gate on SoC arch configs or `COMPILE_TEST`.
- Integration role:
  - Defines which objects in the Makefile are built and whether common core is shared between host/gadget roles.
  - The empty `USB_CDNS_HOST` boolean is used as an internal selector for shared host support.
- Risks:
  - Build-as-module cases are explicitly special-cased; mixed built-in/module combinations matter for object selection.
  - `USB_CDNS3_GADGET` and `USB_CDNS3_HOST` are independent, so code must tolerate host-only or gadget-only builds.
- Study notes:
  - The file describes two related but distinct driver families: `cdns3` vs `cdnsp`.
  - Wrapper configs map cleanly to the glue files in this subset.

## `sources/bpf-next/drivers/usb/cdns3/Makefile`
- Purpose: object composition for Cadence USB drivers and wrappers.
- Important symbols/configuration:
  - `cdns-usb-common-y := core.o drd.o` is the shared DRD base.
  - `cdns3-y := cdns3-plat.o`; gadget support appends `cdns3-gadget.o cdns3-ep0.o`.
  - Tracing objects are added only when gadget support and `CONFIG_TRACING` are enabled.
  - Wrapper modules are standalone objects: `cdns3-pci-wrap.o`, `cdns3-ti.o`, `cdns3-imx.o`, `cdns3-starfive.o`.
  - CDNSP PCI gadget object is composed separately as `cdnsp-udc-pci-y`.
- Dependencies:
  - Uses `ifeq ($(CONFIG_USB),m)` to force shared/common pieces into modules when USB core itself is modular.
  - `CFLAGS_*trace.o := -I$(src)` ensures trace headers are found during generated trace compilation.
- Integration role:
  - Shows architectural split: common DRD core, platform wrapper, gadget layer, optional tracing, and wrapper-specific entrypoints.
- Risks:
  - Build logic is nontrivial for modular USB core; wrong assumptions about built-in vs module linkage will break symbol availability.
  - Trace objects are conditionally built only when gadget support exists.
- Study notes:
  - Use this file to map Kconfig symbols to concrete compilation units in this directory.

## `sources/bpf-next/drivers/usb/cdns3/cdns3-debug.h`
- Purpose: inline debug-format helpers for decoding controller/device interrupts and dumping endpoint TRB rings.
- Important symbols:
  - `cdns3_decode_usb_irq()`: formats `usb_ists` bits into human-readable events.
  - `cdns3_decode_ep_irq()`, `cdns3_decode_epx_irq()`, `cdns3_decode_ep0_irq()`: format endpoint interrupt status.
  - `cdns3_dbg_ring()`: dumps TRB ring contents, dequeue/enqueue indices, free TRBs, and DMA addresses.
- Dependencies:
  - Requires `core.h` for register bit definitions and endpoint/TRB types.
  - Uses `usb_speed_string()`, `le32_to_cpu()`, and `cdns3_trb_virt_to_dma()`.
- Integration role:
  - Pure diagnostics; no control flow. Intended for trace/dev_dbg paths elsewhere.
- Risks:
  - Uses repeated `sprintf` into caller-provided buffers with no visible length parameter; caller must size the buffer safely.
  - `cdns3_dbg_ring()` assumes ring size from `GET_TRBS_PER_SEGMENT(priv_ep->type)` and prints all entries, which can be large.
- Study notes:
  - Good quick reference for which `USB_ISTS_*` / `EP_STS_*` bits the driver considers meaningful.
  - The ring dump exposes the controller’s producer/consumer model used heavily in `cdns3-gadget.c`.

## `sources/bpf-next/drivers/usb/cdns3/cdns3-ep0.c`
- Purpose: endpoint-0 control path for gadget mode, covering setup decoding, standard request handling, status/data stage management, and EP0 request queuing.
- Important symbols:
  - `cdns3_ep0_run_transfer()`: programs up to two TRBs for EP0, including optional ZLP and optional `ERDY`.
  - `cdns3_ep0_delegate_req()`: temporarily drops `priv_dev->lock` and forwards setup requests to the gadget driver’s `->setup()`.
  - Standard request handlers: `cdns3_req_ep0_set_address`, `_set_configuration`, `_get_status`, `_handle_feature`, `_set_sel`, `_set_isoch_delay`.
  - `cdns3_ep0_setup_phase()` drives SETUP -> DATA/STATUS progression and handles delayed status.
  - `cdns3_check_ep0_interrupt_proceed()` is the EP0 IRQ-side state machine.
- Dependencies:
  - Uses register definitions and types from `cdns3-gadget.h`.
  - Calls many helpers from `cdns3-gadget.c`: `cdns3_select_ep`, `cdns3_next_request`, `cdns3_gadget_giveback`, `cdns3_ep_config`, `cdns3_set_hw_configuration`, halt helpers, wakeup helper.
  - Integrates with composite/gadget core APIs and workqueues (`pending_status_wq`).
- Integration role:
  - Owns default control endpoint semantics before non-control endpoints are configured.
  - Bridges hardware events (`SETUP`, `IOC`, `DESCMIS`) to gadget-driver callbacks and request completion.
  - Special-cases deferred `SET_CONFIGURATION`: software completion is queued because the hardware does not interrupt for EP0 status stage.
- Risks:
  - `cdns3_gadget_ep0_set_halt()` is a stub returning `0`; EP0 halt semantics are not implemented here.
  - Delayed-status and `pending_status_request` handling is subtle; correctness depends on `status_completion_no_call` and workqueue timing.
  - Setup processing unlocks around gadget callbacks; readers should watch shared fields like `setup_pending`, `ep0_stage`, `wait_for_setup`.
- Study notes:
  - Follow `cdns3_ep0_setup_phase()` first; it is the clearest map of standard vs delegated control flow.
  - `priv_dev->ep0_stage` is the key software state variable: `CDNS3_SETUP_STAGE`, `DATA_STAGE`, `STATUS_STAGE`.

## `sources/bpf-next/drivers/usb/cdns3/cdns3-gadget.c`
- Purpose: main Cadence gadget-mode implementation for non-EP0 endpoints, request lifecycle, TRB-ring management, interrupt handling, hardware configuration, and silicon workarounds.
- Important symbols:
  - Ring/request helpers: `cdns3_select_ep`, `cdns3_allocate_trb_pool`, `cdns3_ep_inc_enq/deq`, `cdns3_trb_handled`, `cdns3_transfer_completed`.
  - Queueing path: `__cdns3_gadget_ep_queue()`, `cdns3_gadget_ep_queue()`, `cdns3_start_all_request()`, `cdns3_ep_run_transfer()`, `cdns3_ep_run_stream_transfer()`.
  - Completion/unmap path: `cdns3_gadget_giveback()`.
  - Endpoint control: `cdns3_ep_config()`, `cdns3_gadget_ep_enable/disable`, `cdns3_gadget_ep_dequeue`, halt/clear-halt helpers.
  - Device lifecycle: `cdns3_gadget_start/exit`, `cdns3_gadget_udc_start/stop`, IRQ handlers, suspend/resume registration in `cdns3_gadget_init()`.
  - Workarounds:
    - WA1: stale TRB data-address hazard on older controllers.
    - WA2: descriptor-missing / shared FIFO unblock path for older OUT endpoints.
- Dependencies:
  - Depends on `core.h`, `drd.h`, `gadget-export.h`, `cdns3-gadget.h`, trace hooks, DMA APIs, runtime PM, and gadget core.
  - Shares EP0 logic with `cdns3-ep0.c`.
- Integration role:
  - This is the gadget engine behind the platform/core DRD layer.
  - It translates generic `usb_ep_ops`/`usb_gadget_ops` into Cadence register programming and TRB ownership changes.
  - It also registers the device-role driver (`struct cdns_role_driver`) with core DRD code.
- Risks:
  - Very high state complexity: pending vs deferred request lists, stream vs non-stream paths, EP flags, cycle bits, and version-specific branches.
  - WA1/WA2 paths materially alter queueing/completion semantics on pre-V2/V3 hardware.
  - `cdns3_gadget_ep_disable()` polls `ep_cmd` but never stores the poll result into `ret`; timeout reporting looks ineffective.
  - Ring-wrap and link-TRB handling are delicate, especially with `TRBS_PER_SEGMENT == 2`, ISO duplication, and stream endpoints.
  - Many operations rely on endpoint selection caching (`selected_ep`) and holding `priv_dev->lock`.
- Study notes:
  - Read in layers:
    1. Request/list model: deferred vs pending.
    2. TRB ring format and cycle management.
    3. IRQ completion path.
    4. Only then study WA1/WA2.
  - `cdns3_ep_config()` plus `cdns3_gadget_check_config()` explain how on-chip buffer allocation constrains endpoint enablement.
  - Version checks (`DEV_VER_*`) are essential; behavior changes significantly across controller revisions.

## `sources/bpf-next/drivers/usb/cdns3/cdns3-gadget.h`
- Purpose: device-mode register ABI, TRB format, endpoint/request/device data structures, flags, and gadget-side function prototypes.
- Important symbols/configuration:
  - `struct cdns3_usb_regs`: full MMIO layout used by gadget code.
  - Extensive register/bit macros for `USB_CONF`, `USB_STS`, `USB_CMD`, `EP_CFG`, `EP_CMD`, `EP_STS`, capabilities, and DMA AXI controls.
  - TRB definitions: `struct cdns3_trb`, `TRB_*` bitfields, ring sizes, `TRBS_PER_SEGMENT`, ISO/stream ring sizes.
  - Core runtime structs:
    - `struct cdns3_endpoint`: endpoint state, request lists, TRB ring, flags, cycle states, workaround state, stream state.
    - `struct cdns3_request`: usb_request wrapper with TRB span and aligned-buffer metadata.
    - `struct cdns3_device`: gadget instance, register base, EP array, setup/ZLP buffers, PM and control-state fields.
- Dependencies:
  - Linux gadget API, DMA direction API, kernel list/spinlock conventions.
- Integration role:
  - This header is the internal contract for `cdns3-gadget.c` and `cdns3-ep0.c`.
  - Register macros are effectively the device-mode hardware programming model.
- Risks:
  - Several macros appear typo-prone or malformed:
    - `USB_STS_TMODE_SEL` macro name uses `STS` though tied to `USB_CMD`.
    - `DEV_LST_*` macros reference `p` without declaring a parameter.
    - `select_ep_in/select_ep_out` macros also reference `p` instead of an argument.
  - Many flag bits in `cdns3_endpoint` and `cdns3_request` have cross-cutting meaning; bugs tend to be state-machine bugs rather than isolated logic errors.
- Study notes:
  - This is the best place to decode the opaque bit arithmetic in `cdns3-gadget.c`.
  - Start with `struct cdns3_endpoint` and `struct cdns3_request`; almost every runtime path mutates them.

## `sources/bpf-next/drivers/usb/cdns3/cdns3-imx.c`
- Purpose: NXP i.MX glue layer around the Cadence core, handling non-core resets/clocks/register setup, child platform-device creation, and platform suspend/resume hooks.
- Important symbols:
  - `struct cdns_imx`: owns non-core MMIO block, bulk clocks, and populated child device.
  - `cdns_imx_noncore_init()`: waits for PHY clock-valid bits, asserts/deasserts resets, sets OTG mode and interrupt enables.
  - `cdns_imx_platform_suspend()`: host-role-specific platform PM sequence using Cadence OTG/xHCI sideband registers.
  - `cdns_imx_pdata`: injects `platform_suspend` callback and default PM-runtime quirk into the child `cdns,usb3` device.
- Dependencies:
  - Linux clock bulk API, runtime PM, `of_platform_populate`, polling helpers, and Cadence core structures via `core.h`.
  - Uses auxiliary OF data to attach `cdns3_platform_data` to the spawned child.
- Integration role:
  - Parent SoC wrapper that prepares the surrounding PHY/power domain so the generic Cadence core driver can bind as a child.
  - Supplies SoC-specific suspend/resume sequencing back into the common platform driver.
- Risks:
  - `cdns_imx_platform_suspend()` only acts in host role; gadget/OTG cases are intentionally no-ops here.
  - Resume relies on power-loss detection via reset bits; if that heuristic is wrong, non-core reinit may be skipped or repeated incorrectly.
  - Polling timeouts only warn in many cases, so partial-resume situations may continue.
- Study notes:
  - The split is important: this file handles non-core wrapper state, while the generic child platform driver handles the Cadence controller itself.
  - Watch `cdns_imx_auxdata` and `cdns_imx_pdata`; that is the bridge into the common `cdns3-plat.c` path.

## `sources/bpf-next/drivers/usb/cdns3/cdns3-pci-wrap.c`
- Purpose: PCI glue that merges Cadence multi-function PCI resources into a single platform device for the generic `cdns-usb3` driver.
- Important symbols:
  - `struct cdns3_wrap`: persistent wrapper state, shared resource array, registered child platform device.
  - Resource IDs distinguish host IRQ, peripheral IRQ, OTG IRQ, and MMIO regions for host/device/DRD.
  - `cdns3_get_second_fun()`: discovers the sibling PCI function containing the complementary resources.
  - `cdns3_pci_probe()`: accumulates BAR/IRQ resources across the two functions and registers a `cdns-usb3` platform device once both halves are present.
- Dependencies:
  - PCI core, platform-device registration, Cadence PCI device IDs.
- Integration role:
  - Adapts a two-function PCI layout into the resource naming/layout expected by `cdns3-plat.c`.
- Risks:
  - Resource assembly depends on probing both PCI functions and on `devfn` being exactly `0` and `1`.
  - Lifetime management is asymmetric: one function may allocate the shared wrapper, the other triggers platform-device creation.
  - `cdns3_get_second_fun()` does not filter by bus/slot beyond vendor/device and devfn expectations; correctness depends on platform assumptions.
- Study notes:
  - This file does not implement controller logic; it is purely a resource aggregator/adapter.
  - The resource names it assigns (`host`, `peripheral`, `otg`, `xhci`, `dev`) must match the common platform driver’s lookups.

## `sources/bpf-next/drivers/usb/cdns3/cdns3-plat.c`
- Purpose: generic platform driver for Cadence USB3 DRD, wiring IRQ/MMIO/PHY resources into the common Cadence core and delegating role-specific logic.
- Important symbols:
  - `cdns3_plat_probe()`: gathers named IRQs/resources, optional wakeup IRQ, optional USB2/USB3 PHYs, powers PHYs on, and calls `cdns_init()`.
  - `set_phy_power_on/off()`: ordered PHY power sequencing.
  - PM helpers: `cdns3_controller_suspend/resume()`, runtime/system suspend ops, and optional platform-suspend callback dispatch via `cdns->pdata`.
- Dependencies:
  - Expects resources named by wrappers: `host`, `peripheral`, `otg`, `xhci`, `dev`, optional `wakeup`.
  - Uses Cadence core/DRD entrypoints from `core.h`, `drd.h`, and gadget export hooks.
- Integration role:
  - This is the main glue between wrapper-provided resources and the Cadence common core.
  - It sets `cdns->gadget_init = cdns3_gadget_init`, so gadget support is injected from this layer.
  - PM integrates generic controller handling with optional SoC-specific suspend hooks from platform data.
- Risks:
  - Suspend path powers PHYs off before marking `in_lpm`; any races with IRQ/wakeup handling would hit shared state.
  - Runtime PM is conditionally forbidden unless the wrapper sets `CDNS3_DEFAULT_PM_RUNTIME_ALLOW`.
  - Probe assumes both PHY handles can be obtained and initialized even when optional APIs are used; behavior depends on how absent PHYs are represented.
- Study notes:
  - This file is the hub for all wrappers in this subset.
  - Read it together with wrapper files to understand how named resources and `platform_data` quirks flow into the common driver.

## `sources/bpf-next/drivers/usb/cdns3/cdns3-starfive.c`
- Purpose: StarFive SoC glue layer for Cadence USB, configuring syscon strap bits, clocks, resets, child-device population, and PM.
- Important symbols:
  - `struct cdns_starfive`: syscon regmap, reset array, bulk clocks, and syscon offset for USB mode control.
  - `cdns_mode_init()`: programs syscon bits for PLL/refclk/suspend bypass and straps host vs peripheral mode based on `usb_get_dr_mode()`.
  - `cdns_clk_rst_init()/deinit()`: bulk clock enable and reset deassert/assert sequencing.
- Dependencies:
  - Uses `syscon_regmap_lookup_by_phandle_args`, bulk clocks, reset-controller API, OF child population, and `core.h`.
- Integration role:
  - Prepares SoC-level mode/clock/reset state, then populates the generic Cadence child device from DT.
- Risks:
  - Only host and peripheral modes are explicitly handled; default case leaves strap programming unchanged.
  - Mode is configured once at probe based on DT-reported `dr_mode`; there is no visible dynamic DRD switching in this wrapper.
- Study notes:
  - This wrapper is simpler than i.MX/TI: it mostly handles strap bits plus clocks/resets.
  - The single phandle argument `starfive,stg-syscon` supplies the syscon register offset used for USB mode programming.

## `sources/bpf-next/drivers/usb/cdns3/cdns3-ti.c`
- Purpose: TI-specific wrapper for Cadence USBSS, handling wrapper-register reset/init, clock rate encoding, DT-driven options, child population, and runtime PM resume reinitialization.
- Important symbols:
  - `struct cdns_ti`: wrapper MMIO base, USB2/LPM clocks, encoded USB2 refclk rate, and DT option flags (`usb2_only`, `vbus_divider`).
  - `cdns_ti_rate_table[]`: supported USB2 refclk frequencies in kHz; probe maps clock rate to a hardware code.
  - `cdns_ti_reset_and_init_hw()`: asserts reset, writes static config, sets USB2-only and neutral modestrap, then deasserts reset.
  - `cdns_ti_pdata`: injects `CDNS3_DRD_SUSPEND_RESIDENCY_ENABLE` quirk for the child core.
- Dependencies:
  - Clocks, runtime PM, OF child population, `core.h`.
- Integration role:
  - Another parent wrapper that normalizes SoC-specific wrapper state before spawning the generic `cdns,usb3` child.
  - Runtime resume rechecks/reset-initializes the wrapper if the hardware no longer looks initialized.
- Risks:
  - Probe hard-fails on unsupported `usb2_refclk` rates; the allowed table is explicit and narrow.
  - `cdns_ti_runtime_resume()` infers reset state from `USBSS_W1` bits; stale or partial state could trigger unexpected reinit.
  - Uses a fixed “mode none” modestrap in wrapper init; actual role handling is deferred to the generic child/DRD logic.
- Study notes:
  - The main value here is the wrapper-register programming and PM quirk injection; controller functionality remains in the common core.
  - Compare with `cdns3-imx.c` to see the shared pattern: wrapper init + `of_platform_populate()` + child platform data.

## `sources/bpf-next/drivers/usb/cdns3/cdns3-trace.c`
- Purpose: tracepoint definition unit for Cadence gadget tracing.
- Important symbols:
  - `#define CREATE_TRACE_POINTS` before including `cdns3-trace.h` instantiates the tracepoints declared there.
- Dependencies:
  - Requires `cdns3-trace.h`; build flags in the Makefile add `-I$(src)` to make generated trace include paths work.
- Integration role:
  - Pure build artifact source file; no runtime logic besides tracepoint registration emitted by the trace header machinery.
- Risks:
  - None visible in this file itself; correctness depends entirely on the companion trace header and conditional build rules.
- Study notes:
  - This file exists solely because Linux tracepoint definitions must live in exactly one compilation unit.
