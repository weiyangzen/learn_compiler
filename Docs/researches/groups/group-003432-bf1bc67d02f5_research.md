## `sources/bpf-next/drivers/usb/host/ehci-mv.c`
- Purpose/key symbols: Marvell EHCI platform glue with private `struct ehci_hcd_mv` for mode (`MV_USB_MODE_HOST`/`OTG`), MMIO bases, optional OTG PHY, generic PHY, clock, and board `set_vbus()` hook. `mv_ehci_enable()/disable()` sequence clock+PHY, `mv_ehci_reset()` wraps `ehci_setup()` and applies HSIC port-test toggling, and probe computes capability/operational register windows via `U2x_CAPREGS_OFFSET` and `CAPLENGTH_MASK`.
- Dependencies/integration/risks: Integrates with platform data (`mv_usb_platform_data`), DT phy mode, generic PHY/clock frameworks, OTG transceiver registration, and core `ehci_init_driver()` via `platform_overrides.extra_priv_size`. Risks are split host/OTG paths with different power ownership, HSIC magic bits (`BIT(25)`, clearing bits 31:30) that are hardware-specific, and enable/disable asymmetry if OTG or VBUS setup fails mid-probe.

## `sources/bpf-next/drivers/usb/host/ehci-npcm7xx.c`
- Purpose/key symbols: Minimal Nuvoton NPCM7xx EHCI glue; probe sets a 32-bit DMA mask, maps BAR0 directly as EHCI caps/regs at offset 0, and registers `usb_add_hcd()`. PM hooks are thin wrappers over `ehci_suspend()`/`ehci_resume()`.
- Dependencies/integration/risks: Depends on DT compatible `nuvoton,npcm750-ehci`, platform IRQ/resource helpers, and shared EHCI core initialization with no custom overrides. Risk surface is low, but there is no SoC-specific reset/clock handling in-view, so correct behavior is assumed to come from firmware/platform state.

## `sources/bpf-next/drivers/usb/host/ehci-omap.c`
- Purpose/key symbols: TI OMAP3/4 EHCI glue with per-port `usb_phy` tracking in `struct omap_hcd`; probe obtains parent-supplied `usbhs_omap_platform_data`, powers PHY ports according to `pdata->port_mode[]`, enables runtime PM, and writes `EHCI_INSNREG04_DISABLE_UNSUSPEND` to suppress an undocumented unsuspend-on-stop behavior. `ehci_omap_overrides` only extends EHCI private storage.
- Dependencies/integration/risks: Tied to `usb-omap` platform data, DT `phys` phandles, runtime PM, DMA mask coercion, and port-mode constants such as `OMAP_EHCI_PORT_MODE_PHY`. Main risks are hard dependency on parent platform data, lack of return-value checking for `usb_phy_init()/usb_phy_set_suspend()`, and silicon-specific undocumented register programming.

## `sources/bpf-next/drivers/usb/host/ehci-orion.c`
- Purpose/key symbols: Marvell Orion/Armada/AC5 EHCI glue with optional clock gating, MBUS window programming, custom PHY tuning (`orion_usb_phy_v1_setup()`), and an override reset path `ehci_orion_drv_reset()` that may program `USB_SBUSCFG_DEF_VAL` after reset for Armada 3700. DMA mask is selected per compatible through OF match data (`32-bit` vs `34-bit`).
- Dependencies/integration/risks: Integrates with Marvell MBUS DRAM info, optional legacy platform data (`orion_ehci_data`), DT compatibles, and core PM helpers. Risks include many magic register writes from errata/guidelines, polling loops with no timeout around controller reset, and behavior differences between DT and non-DT probe paths for PHY version selection.

## `sources/bpf-next/drivers/usb/host/ehci-pci.c`
- Purpose/key symbols: Main PCI bus glue for EHCI, centered on `ehci_pci_setup()` and `ehci_pci_reinit()`; it sets caps, applies a large vendor/device quirk matrix, discovers optional debug port capability, reads SBRN, and wires PCI suspend/resume into EHCI. Notable quirks toggle `has_tt`, `no_selective_suspend`, `use_dummy_qh`, `amd_pll_fix`, `frame_index_bug`, `has_synopsys_hc_bug`, `is_aspeed`, and Quark threshold register programming.
- Dependencies/integration/risks: Deeply coupled to PCI config space, `pci-quirks.h`, vendor-specific EHCI errata, and the generic `usb_hcd_pci_probe/remove/shutdown` helpers. Study this as the canonical quirk hub; risk is high because behavior is heavily conditioned on device IDs, and several fixes intentionally deviate from spec to survive broken silicon.

## `sources/bpf-next/drivers/usb/host/ehci-platform.c`
- Purpose/key symbols: Generic platform EHCI glue using `usb_ehci_pdata` plus DT defaults; `ehci_platform_reset()` applies platform pre-setup, caps offset, watchdog suppression, and Broadcom FIFO threshold programming, while probe handles clocks, reset controls, endianness flags, TT presence, resume-reset policy, async suspend, and optional R-Car Gen3 “quirk poll” recovery via timer/workqueue. Private state is `struct ehci_platform_priv`.
- Dependencies/integration/risks: Integrates broadly with DT/ACPI, reset/clock frameworks, `usb_ehci_pdata`, companion-device lookup, and PM runtime/state restoration. Main risks are many behavior branches from DT booleans, clock ownership via raw `of_clk_get()/clk_put()`, and the R-Car recovery logic forcibly detaching/reattaching the companion controller, which is invasive but deliberate.

## `sources/bpf-next/drivers/usb/host/ehci-ppc-of.c`
- Purpose/key symbols: PPC Open Firmware EHCI platform driver with a statically defined `hc_driver`; probe maps resources from OF, optionally sets big-endian MMIO/descriptor flags, enables PPC440EPx BMT via `ppc44x_enable_bmt()`, and exposes AMCC USB2.3 workaround state through `ohci_hcctrl_reg` and `has_amcc_usb23`. Remove path may poke OHCI back into operational state with `set_ohci_hcfs()`.
- Dependencies/integration/risks: Depends on OF resource/IRQ APIs, PPC/44x-specific endian and errata support from `ehci.h`, and cross-controller coordination with an OHCI node. Risks are architecture-specific assumptions, direct use of `request_mem_region()` as an OHCI-loaded test, and no visible module init/exit in this excerpt.

## `sources/bpf-next/drivers/usb/host/ehci-ps3.c`
- Purpose/key symbols: PS3 system-bus EHCI driver with custom reset `ps3_ehci_hc_reset()` that forces big-endian MMIO and reprograms internal instruction registers after every controller reset (`ps3_ehci_setup_insnreg()`) to satisfy PS3 erratum 316. Probe manages hypervisor device open, DMA/MMIO regions, PS3 I/O IRQ binding, manual `ioremap()`, and a custom static `hc_driver`.
- Dependencies/integration/risks: Tied to PS3 firmware/hypervisor APIs (`ps3_open_hv_device`, DMA/MMIO regions, IRQ setup) and gated by `FW_FEATURE_PS3_LV1`. Risks are manual resource unwinding with many fail labels, static `dummy_mask` lifetime assumptions, and strong reliance on PS3-specific reset semantics.

## `sources/bpf-next/drivers/usb/host/ehci-q.c`
- Purpose/key symbols: Core async/control-bulk-interrupt queue engine: QTD construction (`qtd_fill`, `qh_urb_transaction`), QH creation/update (`qh_make`, `qh_update`, `qh_refresh`), completion/error handling (`qtd_copy_status`, `qh_completions`, `ehci_urb_done`), async linking/unlinking (`qh_link_async`, `start_unlink_async`, IAA-cycle handling), and interrupt test-mode support. This is where toggle rules, TT-buffer clearing, short-read handling, and silicon-quirk recovery are encoded.
- Dependencies/integration/risks: Depends heavily on `ehci.h` data structures/macros, USB core endpoint/URB APIs, hrtimer-based unlink machinery from `ehci-timer.c`, and periodic scheduling hooks from `ehci-sched.c`. Highest-risk study area: lock/order interactions around overlay state, active/unlinked QHs, TT clearing, and dummy-QTD swapping are subtle and correctness-critical.

## `sources/bpf-next/drivers/usb/host/ehci-sched.c`
- Purpose/key symbols: Periodic scheduler for interrupt and isochronous traffic, including periodic shadow/hardware list maintenance, TT bandwidth accounting (`find_tt`, `reserve_release_*_bandwidth`, `compute_tt_budget`), interrupt QH scheduling/linking, and full ITD/SITD allocation/scheduling/completion pipelines. `iso_stream_schedule()` is the key planner for ISO timing, while `scan_intr()` and `scan_isoc()` reclaim completed periodic work.
- Dependencies/integration/risks: Built directly on `ehci.h` types plus USB bandwidth/time helpers, TT state, and periodic hrtimer events for delayed unlink and descriptor freeing. Risks are algorithmic complexity, many schedule invariants (`phase`, `bw_phase`, masks, wrap handling), and dual scheduler implementations depending on `CONFIG_USB_EHCI_TT_NEWSCHED`.

## `sources/bpf-next/drivers/usb/host/ehci-sh.c`
- Purpose/key symbols: Small SuperH platform glue with a static `hc_driver`, a minimal reset that sets `ehci->caps = hcd->regs`, and a `struct ehci_sh_priv` holding optional interface/function clocks and the HCD pointer. Probe enables `usb_fck` and `usb_ick`, maps MMIO, then calls `usb_add_hcd()`.
- Dependencies/integration/risks: Depends on platform IRQ/resource helpers and legacy `clk_enable/disable` API rather than prepare/unprepare. Risks are lack of DMA-mask setup, lack of module init/exit in the visible snippet, and limited power-management sophistication.

## `sources/bpf-next/drivers/usb/host/ehci-spear.c`
- Purpose/key symbols: ST SPEAr EHCI platform glue with private `struct spear_ehci { struct clk *clk; }`, simple suspend/resume wrappers, a forced 32-bit DMA mask, direct caps-at-offset-0 assumption, and runtime clock enable around `usb_add_hcd()`. Only override is `extra_priv_size`.
- Dependencies/integration/risks: Depends on DT compatible `st,spear600-ehci`, generic platform helpers, and the common EHCI PM hooks. Risk is modest; main assumptions are that register layout starts at 0 and that no additional reset/PHY sequencing is needed.

## `sources/bpf-next/drivers/usb/host/ehci-st.c`
- Purpose/key symbols: STMicroelectronics-specific platform EHCI driver derived from generic platform glue, with private reset/clock/PHY state in `struct st_ehci_platform_priv`. `st_ehci_platform_reset()` programs `AHB2STBUS_INSREG01` thresholds before `ehci_setup()`, and `st_ehci_platform_power_on/off()` coordinates power/reset lines, optional 48 MHz clock, multiple functional clocks, and PHY init/power state.
- Dependencies/integration/risks: Integrates with `usb_ehci_pdata`, reset/clk/PHY frameworks, pinctrl sleep/default transitions, and DT `st,st-ehci-300x`. Risks include ordering sensitivity in power sequencing, partially optional reset handles (`pwr`, `rst`) flowing into unconditional assert/deassert calls, and clock cleanup paths that rely on careful `clk_put()` ordering.

## `sources/bpf-next/drivers/usb/host/ehci-sysfs.c`
- Purpose/key symbols: Sysfs surface for EHCI runtime tuning and inspection: `companion` shows/sets ports handed to companion controllers via `set_owner()`, and `uframe_periodic_max` shows/adjusts the per-microframe periodic bandwidth cap. `create_sysfs_files()` suppresses `companion` for integrated-TT controllers.
- Dependencies/integration/risks: Depends on `ehci_hcd` port bitmaps, `HCS_N_PORTS`, core lock protection for bandwidth updates, and the root-hub/companion ownership mechanism. Main risk is user-triggered runtime reconfiguration: invalid periodic cap reductions are guarded, but port ownership changes can disrupt live devices by design.

## `sources/bpf-next/drivers/usb/host/ehci-timer.c`
- Purpose/key symbols: Central hrtimer event engine for EHCI, using `enabled_hrtimer_events`, per-event deadlines, and `next_hrtimer_event` to multiplex polling and deferred work. Handlers cover schedule state polling (`ehci_poll_ASS/PSS`), controller death cleanup, delayed QH unlink progression, iTD/siTD freeing, lost-IAA recovery, deferred schedule disable, and the I/O watchdog.
- Dependencies/integration/risks: Tightly coupled to async/periodic scheduler state in `ehci-q.c` and `ehci-sched.c`, register command/status bits, and `ehci_work()`. Study note: this file explains many “why is work deferred?” behaviors; risk lies in subtle delayed-event races, but the code explicitly resets/re-enables events under the EHCI lock.

## `sources/bpf-next/drivers/usb/host/ehci-xilinx-of.c`
- Purpose/key symbols: Xilinx OF EHCI glue with a static `hc_driver` and a custom `port_handed_over` callback that emits explanatory warnings when unsupported LS/FS devices are attached. Probe maps OF resources, forces big-endian MMIO and descriptors, inspects `xlnx,support-usb-fs` to decide `has_tt`, and sets caps at `regs + 0x100`.
- Dependencies/integration/risks: Depends on OF resource/IRQ APIs and Xilinx-specific DT properties rather than generic platform data. Main risks are direct property casting with `of_get_property()` and reliance on fixed register/capability layout and endianness assumptions.

## `sources/bpf-next/drivers/usb/host/ehci.h`
- Purpose/key symbols: Core EHCI private ABI/header defining endian-aware HC types (`__hc32`, `cpu_to_hc32`, `hc32_to_cpu`), `struct ehci_hcd`, QTD/QH/ITD/SITD/FSTN layouts, periodic scheduling metadata, TT bookkeeping, quirk flags, timer-event enum ordering, and helper macros such as `QH_NEXT`, `EHCI_LIST_END`, `IS_SHORT_READ`, and `ehci_readl/writel`. It also declares the external core entry points (`ehci_setup`, `ehci_suspend`, `ehci_resume`, `ehci_init_driver`, etc.).
- Dependencies/integration/risks: This header is the contract shared across all glue drivers and the core queue/scheduler/timer code, and it contains multiple config-conditional ABI differences for big-endian descriptors/MMIO and platform quirks. Study this first for field ownership and state machines; risks come from bitfield-heavy hardware overlays and the requirement that timer enum order stay synchronized with tables in `ehci-timer.c`.

## `sources/bpf-next/drivers/usb/host/fhci-dbg.c`
- Purpose/key symbols: Debugfs support for the separate Freescale QUICC Engine FHCI host controller, not EHCI; it tracks IRQ cause statistics in `fhci_dbg_isr()` and exposes register state plus IRQ counters through `regs` and `irq_stat` seqfiles. `fhci_dfs_create()/destroy()` manage the debugfs directory under `usb_debug_root`.
- Dependencies/integration/risks: Depends on `fhci.h`, QE USB register layout, debugfs/seq_file helpers, and HCD-to-device naming. Risk is low and scoped to observability, but register dumps assume the controller/register block remains accessible and meaningful at read time.
