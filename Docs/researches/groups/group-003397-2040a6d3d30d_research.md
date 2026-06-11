## `sources/bpf-next/drivers/uio/uio_netx.c`
- Purpose: PCI UIO driver for specific Hilscher NetX/NetPLC/PLX-based fieldbus cards, exposing dual-port memory and a simple userspace-managed interrupt model.
- Important symbols: PCI IDs for Hilscher/PLX variants; `DPM_HOST_INT_EN0`, `DPM_HOST_INT_STAT0`, `DPM_HOST_INT_MASK`, `DPM_HOST_INT_GLOBAL_EN`; `netx_handler()`, `netx_pci_probe()`, `netx_pci_remove()`.
- Dependencies/integration: uses PCI core, `ioremap()`, and UIO core; probe selects BAR 0 or 2 depending on matched device and registers one `uio_info` mapping plus shared IRQ handler.
- Risks/study notes: interrupt handling is minimal and simply clears global enable; probe returns `-ENODEV` for most failures instead of preserving root cause; manual `iounmap`/region cleanup is symmetric but not devm-managed beyond the `uio_info` allocation.

## `sources/bpf-next/drivers/uio/uio_pci_generic.c`
- Purpose: generic bind-by-`new_id` UIO PCI driver for devices with PCI 2.3 INTx masking support, intended for userspace drivers.
- Important symbols: `struct uio_pci_generic_dev`, `release()`, `irqhandler()`, `probe()`, `pci_check_and_mask_intx()`, `pci_intx_mask_supported()`.
- Dependencies/integration: uses managed PCI enable (`pcim_enable_device`) and managed UIO registration; enumerates PCI BAR memory resources into `info.mem[]` with page-aligned `addr`/`offs`/`size`.
- Risks/study notes: comment explicitly states DMA use is insecure; `release()` forcibly clears bus mastering on close and may wedge hardware; only dynamic IDs are supported (`id_table = NULL`), so deployment depends on sysfs bind/unbind flows.

## `sources/bpf-next/drivers/uio/uio_pci_generic_sva.c`
- Purpose: generic UIO PCI driver variant that binds device access to the calling process address space through IOMMU SVA/PASID.
- Important symbols: `struct uio_pci_sva_dev`, `uio_pci_sva_open()`, `uio_pci_sva_release()`, `iommu_sva_bind_device()`, `iommu_sva_get_pasid()`, `pasid` sysfs attribute.
- Dependencies/integration: uses PCI enable, 64-bit DMA mask, MSI/MSI-X allocation, UIO mappings for PCI memory BARs, and IOMMU SVA APIs; exposes PASID through `dev_groups`.
- Risks/study notes: visible lifetime handling is suspect because `devm_kzalloc()` is paired with explicit `kfree()` in error/remove; `remove()` releases PCI regions even though probe never requested them; IRQ handler always reports `IRQ_HANDLED`; no visible IRQ-vector teardown.

## `sources/bpf-next/drivers/uio/uio_pdrv_genirq.c`
- Purpose: generic platform-device UIO driver that disables IRQs in the interrupt controller and lets userspace acknowledge hardware and re-enable interrupts.
- Important symbols: `struct uio_pdrv_genirq_platdata`, `UIO_IRQ_DISABLED`, `uio_pdrv_genirq_handler()`, `uio_pdrv_genirq_irqcontrol()`, runtime PM open/release hooks.
- Dependencies/integration: supports platform data or firmware-node/devicetree-created `uio_info`; collects `IORESOURCE_MEM` resources into UIO maps; optionally matches OF devices via module parameter `of_id`.
- Risks/study notes: shared IRQs are rejected; correctness depends on userspace properly acknowledging the device before reenabling IRQs; runtime PM calls ignore `pm_runtime_get_sync()` error handling; level-triggered IRQs get `IRQ_DISABLE_UNLAZY` to avoid immediate retrigger storms.

## `sources/bpf-next/drivers/uio/uio_sercos3.c`
- Purpose: UIO PCI driver for the Automata Sercos III card, with kernel-side interrupt masking/unmasking around a cached enable register.
- Important symbols: `struct sercos3_priv`, `IER0_OFFSET`, `ISR0_OFFSET`, `sercos3_disable_interrupts()`, `sercos3_enable_interrupts()`, `sercos3_irqcontrol()`.
- Dependencies/integration: maps PCI BARs 0,2,3,4,5 into `info.mem[0..4]`; uses BAR 4 (`mem[3]`) for interrupt status/enable accesses; registers shared IRQ with UIO core.
- Risks/study notes: file comment already documents race risk if userspace writes the interrupt-enable register directly; setup/unwind is manual across five BAR mappings; failures collapse to `-ENODEV`, losing detail.

## `sources/bpf-next/drivers/usb/Kconfig`
- Purpose: top-level USB subsystem configuration menu for host, dual-role, gadget, PHY, Type-C, and related USB support.
- Important symbols/config: `USB_SUPPORT`, `USB`, `USB_PCI`, `USB_PCI_AMD`, endian capability booleans for OHCI/EHCI/UHCI, and a large set of `source` inclusions for subtrees.
- Dependencies/integration: `USB_SUPPORT` gates the whole menu; `USB` selects `GENERIC_ALLOCATOR`, `USB_COMMON`, and `NLS`; submenus pull in host/core/class/storage/atm/gadget/typec/roles configs.
- Risks/study notes: build topology depends heavily on nested `if USB_SUPPORT` and `if USB`; `USB_PCI` allows non-PCI host-controller builds on SoCs; this file is the feature-entry map for the entire `drivers/usb` tree.

## `sources/bpf-next/drivers/usb/Makefile`
- Purpose: top-level build wiring for USB subsystem subdirectories.
- Important symbols/config: `obj-$(CONFIG_...) += .../` entries for `common`, `core`, `phy`, host-controller families, class/storage/image/serial/misc/atm/gadget/usbip/typec/roles.
- Dependencies/integration: mirrors the Kconfig split; some directories are built from multiple config paths, e.g. `host/` via both `CONFIG_USB_PCI` and specific HCD symbols, `cdns3/` via several CDNS-related configs.
- Risks/study notes: inclusion is coarse-grained at directory level, so per-directory Makefiles control finer object selection; `storage/` is built both for `CONFIG_USB_STORAGE` and unconditionally for `CONFIG_USB`, implying mixed core/driver content there.

## `sources/bpf-next/drivers/usb/atm/Kconfig`
- Purpose: config menu for USB ATM/xDSL modem support.
- Important symbols/config: `USB_ATM` plus modem-specific drivers `USB_SPEEDTOUCH`, `USB_CXACRU`, `USB_UEAGLEATM`, `USB_XUSBATM`.
- Dependencies/integration: `USB_ATM` depends on `ATM` and selects `CRC32`; several modem drivers select `FW_LOADER`, reflecting firmware-at-probe behavior in the sources.
- Risks/study notes: `USB_XUSBATM` is explicitly generic/userspace-assisted and requires vendor/product/endpoint module parameters; firmware availability is an expected runtime dependency for the other three drivers.

## `sources/bpf-next/drivers/usb/atm/Makefile`
- Purpose: build map for USB ATM drivers and shared core.
- Important symbols/config: `cxacru.o`, `speedtch.o`, `ueagle-atm.o`, `usbatm.o`, `xusbatm.o`.
- Dependencies/integration: `usbatm.o` is built whenever `CONFIG_USB_ATM` is enabled; modem-specific objects depend on their individual symbols and link against the shared `usbatm` core APIs.
- Risks/study notes: the core/module layering is explicit here: protocol-specific drivers are thin wrappers over `usbatm` plus hardware-specific firmware/control logic.

## `sources/bpf-next/drivers/usb/atm/cxacru.c`
- Purpose: Conexant AccessRunner USB ADSL modem driver built on `usbatm`, including firmware upload, control-channel protocol, polling, and extensive sysfs status/config exposure.
- Important symbols: `struct cxacru_data`, CM/FW request enums, `cxacru_cm()`, `cxacru_cm_get_array()`, `cxacru_fw()`, `cxacru_heavy_init()`, `cxacru_bind()/unbind()`, `cxacru_poll_status()`, macro-generated sysfs attributes.
- Dependencies/integration: depends on `usbatm` callbacks (`bind`, `heavy_init`, `atm_start`, `unbind`), firmware loader (`cxacru-fw.bin`, optional `cxacru-bp.bin`), USB URBs/completions, delayed work for line/card polling, and ATM core for line state signalling.
- Risks/study notes: command transport is packetized into fixed 64-byte control frames with explicit timeout/unlink logic; firmware/boot-ROM patch paths are device-type specific; polling and ADSL state transitions are mutex-coordinated but still state-heavy; sysfs write paths (`adsl_state`, `adsl_config`) are privileged and directly drive modem behavior.

## `sources/bpf-next/drivers/usb/atm/speedtch.c`
- Purpose: Alcatel SpeedTouch USB xDSL modem driver using `usbatm`, with two-stage firmware upload, optional isochronous mode, status polling, and interrupt-assisted line-state updates.
- Important symbols: module parameters `altsetting`, `dl_512_first`, `enable_isoc`, `sw_buffering`, `BMaxDSL`, `ModemMode`, `ModemOption`; `speedtch_upload_firmware()`, `speedtch_test_sequence()`, `speedtch_read_status()`, `speedtch_check_status()`, `speedtch_bind()/unbind()`.
- Dependencies/integration: uses `usbatm` lifecycle plus vendor-specific control/bulk transactions; claims all device interfaces, may switch altsettings, may reset the device if firmware is not already present, and drives ATM line state through polling/work/timers.
- Risks/study notes: hardware init relies on opaque “magic” vendor requests and firmware naming fallback by device revision; shutdown is concurrency-sensitive because interrupt URB and resubmit timer can reschedule each other; module parameters are snapshotted into per-device state during bind to avoid later races.

## `sources/bpf-next/drivers/usb/atm/ueagle-atm.c`
- Purpose: ADI 930 / Eagle-family USB ADSL modem driver with both pre-firmware and post-firmware device flows, DSP page loading, CMV configuration, a monitor/reboot kernel thread, and sysfs statistics.
- Important symbols: `struct uea_softc`, chip/annex macros, firmware-name constants, `uea_load_firmware()`, `request_dsp()`, `uea_load_page_e1/e4()`, `uea_cmv_e1/e4()`, `uea_stat_e1/e4()`, `uea_start_reset()`, `uea_kthread()`, sysfs `stat_*` attrs.
- Dependencies/integration: layered on `usbatm`; uses request_firmware/request_firmware_nowait, interrupt URB callbacks, workqueue for DSP page delivery, waitqueues/completions for CMV acking, and a long-lived kthread for boot/state monitoring.
- Risks/study notes: this is the most stateful modem driver in the subset, with multiple chip families, two CMV formats, annex selection, optional isochronous RX, and reboot-on-error behavior; firmware integrity is explicitly checked via CRC/layout validators; probe resets the USB device and uses global per-module arrays (`altsetting`, `sync_wait`, `cmv_file`, `annex`) indexed by a global `modem_index`.

## `sources/bpf-next/drivers/usb/atm/usbatm.c`
- Purpose: shared USB ATM/xDSL core implementing URB management, ATM AAL5 cell reassembly/segmentation, ATM device registration, VCC tracking, heavy-init threading, and disconnect cleanup.
- Important symbols: `struct usbatm_vcc_data`, `struct usbatm_control`, `usbatm_usb_probe()`, `usbatm_usb_disconnect()`, `usbatm_atm_init()`, `usbatm_rx_process()`, `usbatm_tx_process()`, `usbatm_extract_one_cell()`, `usbatm_write_cells()`.
- Dependencies/integration: mini-drivers supply a `struct usbatm_driver` from `usbatm.h`; core allocates RX/TX URBs, schedules tasklets, creates ATM devices, and delegates hardware-specific bind/heavy_init/atm_start/atm_stop/unbind hooks.
- Risks/study notes: concurrency is spread across tasklets, timers, a heavy-init kthread, ATM callbacks, and disconnect serialization; correctness depends on careful teardown ordering; AAL5 handling assumes cell/padding layout from driver-provided `rx_padding`/`tx_padding`; init rejects kernels where the custom skb control block would overflow `skb->cb`.

## `sources/bpf-next/drivers/usb/atm/usbatm.h`
- Purpose: public interface for USB ATM mini-drivers and shared core state.
- Important symbols: `UDSL_SKIP_HEAVY_INIT`, `UDSL_USE_ISOC`, `UDSL_IGNORE_EILSEQ`; `struct usbatm_driver`, `struct usbatm_channel`, `struct usbatm_data`; `usbatm_usb_probe()`, `usbatm_usb_disconnect()`, `to_usbatm_driver_data()`.
- Dependencies/integration: ties modem-specific drivers to the `usbatm.c` core via lifecycle callbacks and endpoint/padding parameters; also provides logging helpers that bridge USB and ATM contexts.
- Risks/study notes: comments define the expected callback order (`bind`, `heavy_init`, `atm_start`, …, `atm_stop`, `unbind`); `to_usbatm_driver_data()` reflects a deliberate lifetime convention where `driver_data` is cleared after unbind.

## `sources/bpf-next/drivers/usb/atm/xusbatm.c`
- Purpose: generic “dumb” `usbatm` wrapper for USB DSL modems initialized in userspace, configured entirely through module parameters.
- Important symbols: parameter arrays `vendor`, `product`, `rx_endpoint`, `tx_endpoint`, `rx_padding`, `tx_padding`, `rx_altsetting`, `tx_altsetting`; `xusbatm_find_intf()`, `xusbatm_bind()/unbind()`, `xusbatm_init()`.
- Dependencies/integration: constructs up to `XUSBATM_DRIVERS_MAX` synthetic `usb_device_id` and `usbatm_driver` entries at module init, then hands matching devices to `usbatm_usb_probe()`.
- Risks/study notes: correctness depends on matching parameter-array lengths and accurate endpoint/altsetting values from userspace; MAC/ESI is randomized because the driver has no device-specific control plane; interface claiming/release is manual.

## `sources/bpf-next/drivers/usb/c67x00/Makefile`
- Purpose: build definition for the Cypress C67X00 USB controller support.
- Important symbols/config: single module `c67x00.o` composed from `c67x00-drv.o`, `c67x00-ll-hpi.o`, `c67x00-hcd.o`, `c67x00-sched.o`.
- Dependencies/integration: built under `CONFIG_USB_C67X00_HCD`; shows the split between platform/common driver, HPI low-level transport, HCD logic, and scheduler.
- Risks/study notes: `c67x00-sched.o` is referenced but not visible in this prompt, so queueing/bandwidth details in the HCD are only partially visible here.

## `sources/bpf-next/drivers/usb/c67x00/c67x00-drv.c`
- Purpose: platform/common driver for Cypress C67X00, responsible for memory/IRQ setup, low-level initialization, and per-SIE subdriver probing.
- Important symbols: `c67x00_probe_sie()`, `c67x00_remove_sie()`, `c67x00_irq()`, `c67x00_drv_probe()`, `c67x00_drv_remove()`, `C67X00_SIE_HOST`.
- Dependencies/integration: consumes platform resources and `struct c67x00_platform_data`; initializes HPI and low-level logic, requests the platform IRQ, resets the device, and dispatches each SIE to host-mode probe if configured.
- Risks/study notes: interrupt loop retries up to eight times before warning that status remains pending; only host mode is implemented in this visible subset; resource management is fully manual (`request_mem_region`, `ioremap`, `request_irq`).

## `sources/bpf-next/drivers/usb/c67x00/c67x00-hcd.c`
- Purpose: USB host-controller driver layer for a C67X00 SIE, including root-hub emulation, port reset/control, interrupt dispatch, and registration with the USB HCD core.
- Important symbols: root-hub descriptor `c67x00_hub_des`, `c67x00_hub_control()`, `c67x00_hub_status_data()`, `c67x00_hcd_irq()`, `c67x00_hcd_probe()`, `c67x00_hcd_remove()`, `c67x00_hc_driver`.
- Dependencies/integration: plugs into USB HCD APIs (`usb_create_hcd`, `usb_add_hcd`, `usb_remove_hcd`) and delegates schedule activity to `c67x00_sched_*`; interacts with low-level register helpers for frame, port, and interrupt state.
- Risks/study notes: only USB1.1 host mode is exposed (`HCD_USB11 | HCD_MEMORY`); many hub requests are stubbed/minimal; periodic scheduling behavior depends on unseen scheduler code and the bandwidth constants from the header.

## `sources/bpf-next/drivers/usb/c67x00/c67x00-hcd.h`
- Purpose: HCD-private definitions for C67X00 host mode, especially scheduling/bandwidth policy and controller-private state layout.
- Important symbols: frame-budget constants `TOTAL_FRAME_BW`, `DEFAULT_EOT`, `MAX_FRAME_BW_STD`, `MAX_FRAME_BW_ISO`; `struct c67x00_hcd`; scheduler prototypes such as `c67x00_sched_kick()`.
- Dependencies/integration: used by both common HCD code and scheduler implementation; embeds HCD-private state under `usb_hcd->hcd_priv` and provides conversion helpers.
- Risks/study notes: comments explain the core tradeoff between bulk throughput and isochronous deadline handling; visible state includes separate tracking for total and periodic bandwidth plus controller memory address windows for TD/data buffers.

## `sources/bpf-next/drivers/usb/c67x00/c67x00-ll-hpi.c`
- Purpose: low-level HPI transport and mailbox/LCP protocol for talking to C67X00 hardware, including register access, memory access, controller reset, host-port init, and interrupt completion handling.
- Important symbols: HPI register constants, `hpi_read/write_*`, `c67x00_ll_hpi_status()`, `c67x00_comm_exec_int()`, `c67x00_ll_reset()`, `c67x00_ll_husb_*()`, `c67x00_ll_read_mem_le16()`, `c67x00_ll_write_mem_le16()`.
- Dependencies/integration: used by `c67x00-drv.c` and `c67x00-hcd.c`; synchronizes register access with a spinlock and LCP command execution with a mutex plus completion.
- Risks/study notes: code assumes HPI access is safe from IRQ context and enforces device timing with `ndelay(125ns)`; several command failures call `BUG_ON()` because callers have no recovery path; endianness handling is explicit and asymmetric (`addr` in CPU endian, data in little-endian), which is a key point when studying binary/protocol correctness.
