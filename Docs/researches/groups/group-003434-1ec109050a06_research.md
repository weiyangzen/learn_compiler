## `sources/bpf-next/drivers/usb/host/octeon-hcd.c`
- Purpose: full Cavium Octeon USB 2.0 host controller driver, implementing its own transfer scheduler, root-hub emulation, DMA/FIFO handling, split transactions, and Linux `hc_driver`/`platform_driver` glue.
- Important symbols/config: `struct octeon_hcd` is the controller state; `struct cvmx_usb_pipe` and `struct cvmx_usb_transaction` model queued endpoint work; `CVMX_USB_INITIALIZE_FLAGS_*` selects refclock and DMA mode; `MAX_CHANNELS`, `MAX_TRANSFER_BYTES`, and `MAX_TRANSFER_PACKETS` encode hardware limits; `USB_SET_FIELD32` is the core CSR read-modify-write helper.
- Dependencies: Linux USB HCD core (`usb_hcd`, URBs, root-hub callbacks), Octeon CSR/MMIO helpers from `<asm/octeon/octeon.h>`, and register/bitfield definitions from `octeon-hcd.h`; device-tree properties drive clock type/rate and compatible matching.
- Integration role: `octeon_hc_driver` wires controller lifecycle (`start/stop`), URB queueing/dequeueing, frame reads, DMA map/unmap, and hub operations; `octeon_usb_probe()` initializes clocks/PHY/reset sequencing, model-specific errata workarounds, DMA mask, IRQ, and HCD registration.
- Risks: the transfer state machine is complex, especially split transactions and no-DMA fallback; isochronous bookkeeping repurposes `urb->setup_packet` as private storage; several paths depend on exact CSR semantics and Octeon model errata; scheduling and completion logic are lock-sensitive and tightly coupled to `actual_bytes`, PID toggles, and frame timing.
- Study notes: read this in the order `probe -> cvmx_usb_initialize -> open/submit -> schedule/start_channel -> poll_channel -> complete`; the control-transfer stage machine and split-transaction handling are the densest logic; root-hub support is minimal and single-port.

## `sources/bpf-next/drivers/usb/host/octeon-hcd.h`
- Purpose: hardware ABI header for the Octeon USB host block, defining register address macros and documented bitfield unions for core, host-channel, clock, DMA, and PHY-adjacent CSRs.
- Important symbols/config: `CVMX_USBCX_*` and `CVMX_USBNX_*` macros compute per-block CSR addresses; unions such as `cvmx_usbcx_gintsts`, `cvmx_usbcx_hccharx`, `cvmx_usbcx_hctsizx`, `cvmx_usbcx_hprt`, `cvmx_usbnx_clk_ctl`, and `cvmx_usbnx_usbp_ctl_status` expose exact bit layouts used throughout `octeon-hcd.c`.
- Dependencies: relies on `<asm/bitfield.h>` and external Octeon address helpers like `CVMX_ADD_IO_SEG`; no behavior exists here beyond register encoding.
- Integration role: this is the register contract for all CSR accesses in the Octeon driver, including initialization, FIFO sizing, interrupt decode, per-channel programming, and root-hub status extraction.
- Risks: these unions are hardware-facing and therefore brittle; any bitfield layout, endianness, or address-calculation mismatch would silently corrupt controller behavior; only the visible subset of registers is modeled here, so higher-level logic depends on these definitions being exact.
- Study notes: separate the namespace mentally into `USBC` core/host registers versus `USBN` wrapper/clock/DMA/PHY registers; the long comments are effectively the programming manual the `.c` file follows.

## `sources/bpf-next/drivers/usb/host/ohci-at91.c`
- Purpose: AT91/Atmel/Microchip platform glue for the generic OHCI driver, adding clock control, board-specific VBUS/overcurrent handling, and suspend/resume integration with SFR or SMC firmware hooks.
- Important symbols/config: `struct at91_usbh_data` stores per-port GPIO-backed power/overcurrent state; `struct ohci_at91_priv` stores clocks plus suspend-control metadata; `ohci_at91_hub_control()` and `ohci_at91_hub_status_data()` override generic root-hub behavior to reflect board wiring.
- Dependencies: generic `ohci.h` core, platform clocks, GPIO descriptors, `regmap`/`syscon`, ARM SMCCC, AT91 SFR definitions, and DT properties such as `num-ports` and optional `microchip,suspend-smc-id`.
- Integration role: `usb_hcd_at91_probe()` builds the HCD, maps registers, acquires clocks, sets `ohci->num_ports`, starts the controller clock/reset state, and registers the shared OHCI HCD; PM callbacks stop clocks or use wakeup-aware suspend policy.
- Risks: power and overcurrent behavior are partly synthetic and depend on optional GPIOs/platform data; error handling logs and continues for some GPIO acquisition failures, so feature support can degrade silently; suspend behavior changes depending on whether SMC or syscon support is available.
- Study notes: the interesting parts are not the OHCI core but the glue overrides around `POWER`, `SUSPEND`, and overcurrent reporting; this file assumes the controller is a generic OHCI block with AT91-specific board control around it.

## `sources/bpf-next/drivers/usb/host/ohci-da8xx.c`
- Purpose: TI DA8xx/OMAP-L1x OHCI bus glue that layers PHY/clock/regulator management and custom root-hub power/overcurrent behavior on top of the generic OHCI core.
- Important symbols/config: `struct da8xx_ohci_hcd` holds the HCD, USB11 clock/PHY, optional VBUS regulator, regulator notifier, and optional OC GPIO; `ohci_da8xx_reset()` corrects the hardware’s misreported root-hub topology; `orig_ohci_hub_control`/`orig_ohci_hub_status_data` preserve generic handlers before override.
- Dependencies: generic OHCI core plus Linux clk/phy/regulator/gpio/platform APIs and DT matching via `"ti,da830-ohci"`.
- Integration role: probe allocates an HCD with private state, acquires resources, installs overcurrent IRQ/notifier support, maps registers, and calls `usb_add_hcd`; hub overrides expose board-level power and OC state back through USB hub requests.
- Risks: `ocic_mask` is a file-global `volatile u16`, so overcurrent state is not scoped per controller instance; power/OC logic is split between GPIO and regulator paths; reset/hub behavior relies on board-specific correction because hardware advertises two ports while only one is wired.
- Study notes: focus on `ohci_da8xx_reset()` and the hub overrides, since that is where the generic OHCI view is reshaped to match DA8xx hardware reality.

## `sources/bpf-next/drivers/usb/host/ohci-dbg.c`
- Purpose: debugfs-backed diagnostics for OHCI, dumping controller registers, root-hub status, async/periodic schedules, and TD/ED internals for live inspection.
- Important symbols/config: `ohci_dump_status()`, `ohci_dump_roothub()`, `ohci_dump_ed()`, and `ohci_dump_td()` decode hardware/software state; `struct debug_buffer` owns one lazily filled page per opened debug file; `create_debug_files()` exposes `async`, `periodic`, and `registers`.
- Dependencies: generic OHCI register helpers/types, `debugfs`, VFS file operations, and page allocation helpers; this is diagnostic code rather than transport logic.
- Integration role: intended to be called by the main OHCI core to create/remove per-bus debugfs nodes; the file operations snapshot current scheduler/register state for userspace readers.
- Risks: debug output is inherently racy relative to live hardware; some dumps hold the controller spinlock while formatting; periodic schedule deduplication is capped (`DBG_SCHED_LIMIT`), so very large schedules may be partially summarized.
- Study notes: this file is a good reference for understanding OHCI ED/TD fields and scheduler structure; `show_list()` and `fill_periodic_buffer()` are especially useful for mapping in-memory queue topology.

## `sources/bpf-next/drivers/usb/host/ohci-exynos.c`
- Purpose: Samsung Exynos OHCI platform glue that adds clock/PHY lifecycle handling, DT PHY discovery, legacy-binding compatibility, and suspend/resume around the generic OHCI host driver.
- Important symbols/config: `struct exynos_ohci_hcd` stores the controller clock, saved `of_node`, up to three PHY handles, and a `legacy_phy` flag; `exynos_ohci_get_phy()` supports both modern `phys` bindings and legacy per-child PHY nodes.
- Dependencies: generic OHCI core, Linux clk and phy frameworks, platform/OF APIs, and DT compatible `"samsung,exynos4210-ohci"`.
- Integration role: probe coerces a 32-bit DMA mask, allocates the HCD, gets PHYs and `usbhost` clock, maps registers/IRQ, powers PHYs, temporarily suppresses `of_node` for legacy binding conflicts, then registers the HCD; PM callbacks power down PHYs and clock around `ohci_suspend()`/`ohci_resume()`.
- Risks: PHY handling assumes fixed `PHY_NUMBER == 3` and iterates all slots during enable/disable, so correctness depends on how missing entries are represented; the temporary `pdev->dev.of_node = NULL` workaround is invasive and easy to overlook; resume ignores the return value of `clk_prepare_enable()`.
- Study notes: most logic is glue, not OHCI core behavior; the main thing to study is how PHY acquisition supports both old and new DT conventions and why `of_node` is intentionally rewritten during probe.
