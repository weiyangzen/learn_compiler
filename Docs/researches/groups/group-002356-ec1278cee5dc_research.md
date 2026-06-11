## `sources/bpf-next/drivers/net/can/flexcan/flexcan-core.c`
- Purpose: main SocketCAN platform driver for NXP/Freescale FlexCAN IP. It defines the MMIO register model, SoC-specific quirk tables, device probe/open/close/suspend flows, RX/TX paths, error handling, and CAN/CAN-FD bit-timing programming.
- Important symbols/configuration: `struct flexcan_regs` maps the full register block including classic and FD regions; `struct flexcan_mb` models message buffers; quirked `flexcan_devtype_data` instances select behavior per compatible; `flexcan_bittiming_const`, `flexcan_fd_bittiming_const`, and `flexcan_fd_data_bittiming_const` describe timing limits exposed to the CAN core.
- Dependencies: heavy use of the Linux CAN core (`alloc_candev`, `open_candev`, `can_rx_offload_*`, `can_bus_off`, `can_change_state`), runtime PM, IRQ, clocks, regulators/PHYs, DT matching, SCFW/SCMI/`regmap` stop-mode plumbing, and helpers/macros from `flexcan.h`.
- Integration role: `flexcan_probe()` binds platform/OF devices, selects endianness handlers, validates quirk combinations, registers the CAN netdev, and enables optional wakeup support. `flexcan_open()/close()` manage RX offload, transceiver power, IRQ registration, chip start/stop, and queue state.
- RX/TX path: TX is single-mailbox based via `flexcan_start_xmit()` with echo skb support and erratum handling for reserved MB writes. RX uses either hardware FIFO or mailbox mode through `can_rx_offload`, with `flexcan_mailbox_read()` decoding classic or FD frames and `flexcan_irq()` multiplexing RX, TX-complete, ESR-based state changes, and bus errors.
- Risks: behavior is highly quirk-driven, so wrong match data can silently break RX mode, FD, ECC, or stop-mode sequencing; several flows rely on polling for hardware ack bits with tight timeouts; state/error interrupt logic is subtle because some IP variants lack warning/passive IRQ wiring and the driver dynamically toggles error IRQ enablement to compensate.
- Study notes: trace `FLEXCAN_QUIRK_USE_RX_MAILBOX` and `FLEXCAN_QUIRK_SUPPORT_FD` first, because they change buffer sizing, interrupt masks, and register programming; the `register_flexcandev()` preflight FIFO-enable check is also important because it rejects unsupported/older cores early.

## `sources/bpf-next/drivers/net/can/flexcan/flexcan-ethtool.c`
- Purpose: exposes a small ethtool control surface for FlexCAN, mainly ring sizing visibility and one private flag controlling RTR-capable RX mode selection.
- Important symbols/configuration: `FLEXCAN_PRIV_FLAGS_RX_RTR` maps to string `"rx-rtr"`; `flexcan_get_ringparam()` reports mailbox/FIFO depth; `flexcan_set_priv_flags()` flips `FLEXCAN_QUIRK_USE_RX_MAILBOX` depending on hardware capabilities and desired RTR reception behavior.
- Dependencies: uses `struct flexcan_priv` from `flexcan.h` and netdev ethtool hooks; relies on inline helpers `flexcan_active_rx_rtr()`, `flexcan_supports_rx_mailbox[_rtr]()`, and `flexcan_supports_rx_fifo()`.
- Integration role: `flexcan_ethtool_ops` is assigned in `flexcan_probe()`, letting userspace inspect effective RX/TX pending counts and switch between FIFO and mailbox RX policy when the interface is down.
- Risks: the private-flag logic mutates the copied `devtype_data.quirks` at runtime, so behavior depends on current quirk state, not immutable hardware description; the user-facing log text in `flexcan_set_priv_flags()` describes mailbox activation when RTR is disabled, which is easy to misread because mailbox mode may reduce capability versus FIFO mode.
- Study notes: this file is small but important because it is the only visible runtime policy switch for FlexCAN RX mode selection.

## `sources/bpf-next/drivers/net/can/flexcan/flexcan.h`
- Purpose: shared private header for the FlexCAN driver family, defining quirk bits, private driver state, and capability helpers used by core and ethtool code.
- Important symbols/configuration: quirk bitfield constants encode IP limitations/features such as broken warning/passive IRQs, mailbox vs FIFO RX, FD/ECC support, stop-mode setup methods, mailbox count, and secondary IRQ lines; `struct flexcan_priv` holds CAN core state, RX offload, MMIO pointers, clocks, transceiver handles, masks, IRQ numbers, and endianness-aware `read/write` callbacks.
- Dependencies: includes `linux/can/rx-offload.h`; references forward-declared MMIO structs defined in `flexcan-core.c`; declares external `flexcan_ethtool_ops`.
- Integration role: central contract between source files. The inline helpers abstract “supported” vs “currently active” RX features from raw quirk bits, which ethtool and core logic both consume.
- Risks: `devtype_data` is copied into `flexcan_priv` and later mutated, so quirk bits are both hardware description and runtime mode state; any new quirk must be audited across probe, open, RX setup, PM, and ethtool code paths.
- Study notes: the capability helpers clarify a key design choice: mailbox support, RTR-over-mailbox support, and active mailbox mode are distinct states.

## `sources/bpf-next/drivers/net/can/grcan.c`
- Purpose: full SocketCAN driver for Aeroflex Gaisler GRCAN/GRHCAN controllers, including register definitions, DMA ring management, NAPI RX/TX handling, bit timing, sysfs/module configuration, and recovery for older hardware TX bugs.
- Important symbols/configuration: `struct grcan_registers` maps controller/DMA registers; `struct grcan_dma` and ring helpers (`grcan_ring_add/sub`, `grcan_txspace`) manage cyclic TX/RX buffers; `struct grcan_priv` tracks DMA, echo skb bookkeeping, reset state, and workaround timers; module/sysfs config controls physical interface selects and DMA buffer sizes.
- Dependencies: Linux CAN core, NAPI, DMA coherent allocation, OF/platform probing, sysfs attributes, module params, and endianness-aware MMIO helpers.
- Integration role: `grcan_probe()` reads `freq`, maps registers/IRQ, sanitizes module parameters, and registers a CAN netdev via `grcan_setup_netdev()`. Open allocates DMA rings and echo storage, requests IRQ, starts NAPI, and enables hardware.
- RX/TX/error flow: RX is DMA-ring based and drained in `grcan_poll()`; TX queues directly into the DMA ring with echo skb ownership transferred after bug checks; `grcan_interrupt()` disables RX/TX IRQs and defers data handling to NAPI, while `grcan_err()` translates status/IRQ bits into CAN state transitions and error frames.
- Risks: concurrency is delicate. `priv->lock` protects queue wake/stop, echo index updates, and reset state because running-reset logic can overlap with TX completion; hardware bug mitigation (`need_txbug_workaround`) depends on timers and precise `ONGOING`/pointer interpretation, so regressions here could hang or drop TX silently.
- Study notes: the comments around `eskbp` and “running reset” are essential; they explain the custom echo accounting and why TX queue control cannot rely on simpler CAN helper patterns.

## `sources/bpf-next/drivers/net/can/ifi_canfd/Kconfig`
- Purpose: Kconfig entry that enables the IFI CAN_FD platform driver as `CONFIG_CAN_IFI_CANFD`.
- Important symbols/configuration: `depends on HAS_IOMEM`; `tristate` build option; help text describes an FPGA/CPLD soft IP attached through the platform bus.
- Dependencies: build-time only; no runtime logic here.
- Integration role: gates compilation of `ifi_canfd.o` from the local Makefile.
- Risks: none in code, but it exposes no additional dependency checks beyond MMIO presence.
- Study notes: useful only as the top-level enablement point for the IFI driver.

## `sources/bpf-next/drivers/net/can/ifi_canfd/Makefile`
- Purpose: build rule for the IFI CANFD driver.
- Important symbols/configuration: `obj-$(CONFIG_CAN_IFI_CANFD) += ifi_canfd.o`.
- Dependencies: tied directly to the Kconfig symbol above.
- Integration role: single-object module; all runtime logic is concentrated in `ifi_canfd.c`.
- Risks: none visible.
- Study notes: confirms there are no split compilation units for this driver in the provided subset.

## `sources/bpf-next/drivers/net/can/ifi_canfd/ifi_canfd.c`
- Purpose: SocketCAN platform driver for the IFI CANFD controller, covering register definitions, classic/FD RX/TX, state/error handling, filter setup, NAPI polling, and controller start/stop.
- Important symbols/configuration: the file defines a dense register ABI (`IFI_CANFD_*` offsets/bits), `struct ifi_canfd_priv`, one shared bit-timing constant reused for arbitration and data phases, and a fixed three-filter setup in `ifi_canfd_set_filters()` that accepts standard, extended, and CAN-FD traffic.
- Dependencies: Linux CAN core, NAPI, platform/OF APIs, ethtool timestamp info, and MMIO via `readl/writel`.
- Integration role: `ifi_canfd_plat_probe()` verifies IP identity/revision, allocates/registers a CAN netdev, reads the controller’s advertised CAN clock from hardware, enables FD capabilities, and binds NAPI/IRQ/netdev ops.
- RX/TX/error flow: RX is FIFO-based and drained in NAPI via `ifi_canfd_do_rx_poll()`/`ifi_canfd_read_fifo()`; TX uses a single echo slot and wakes the queue on TX FIFO interrupts; `ifi_canfd_handle_state_errors()`, `ifi_canfd_handle_lost_msg()`, and `ifi_canfd_handle_lec_err()` translate hardware flags into CAN state/error frames.
- Risks: only one TX echo slot is allocated (`alloc_candev(..., 1)`), so the driver assumes hardware serializes TX completions tightly; ID packing/unpacking for extended frames is nontrivial because standard and extended portions are swapped in hardware registers; error-counter interrupt enable uses `IFI_CANFD_INTERRUPT_ERROR_COUNTER` in `ifi_canfd_irq_enable()`, which stands out because the function otherwise writes IRQ mask bits.
- Study notes: start with `ifi_canfd_start()` and `ifi_canfd_isr()/ifi_canfd_poll()` to understand the lifecycle; the register naming makes the hardware contract readable despite the large constant block.

## `sources/bpf-next/drivers/net/can/janz-ican3.c`
- Purpose: driver for the Janz MODULbus VMOD-ICAN3 interface, built around a firmware-mediated shared-memory protocol rather than direct CAN controller registers.
- Important symbols/configuration: dual-port-memory page layout constants, old/new/fast host-interface message formats (`struct ican3_msg`, `struct ican3_new_desc`, `struct ican3_fast_desc`), firmware message IDs, and `struct ican3_dev` which tracks DPM paging, firmware type, queue positions, completions, echo queue, and NAPI state.
- Dependencies: Linux CAN core plus CAN skb/error helpers, platform resources, MODULbus/Janz MFD headers, raw `ioremap`, and completions for firmware query/response synchronization.
- Integration role: `ican3_probe()` maps DPM and control windows, requests the shared IRQ, starts NAPI, performs firmware reset/startup, switches through old -> new -> fast host interfaces, and then registers the CAN netdev with sysfs attributes for termination and firmware info.
- RX/TX/error flow: control-plane messages are exchanged through old/new mailbox protocols; actual CAN frames use the fast interface descriptor rings. RX NAPI first drains control messages (`ican3_recv_msg()`/`ican3_handle_message()`), then fast CAN frames via `ican3_recv_skb()`. TX builds `ican3_fast_desc` entries and uses a private echo skb queue because hardware lacks normal TX-done signaling.
- Risks: page-windowed DPM access is globally serialized with `mod->lock`; any missed locking would corrupt cross-page reads/writes. The firmware protocol is stateful and mixed-mode, so startup failures can happen at several transition points. Echo handling is heuristic for hardware loopback (`ican3_echo_skb_matches()`), which may be fragile if firmware alters frame representation.
- Study notes: the file’s key concept is that “CAN driver” logic is split between Linux and module firmware. Understanding `ican3_startup_module()` and the three host-interface layers is more important than the netdev ops initially.

## `sources/bpf-next/drivers/net/can/kvaser_pciefd/Makefile`
- Purpose: build rule for the Kvaser PCIe FD driver.
- Important symbols/configuration: `obj-$(CONFIG_CAN_KVASER_PCIEFD) += kvaser_pciefd.o` and composite object list `kvaser_pciefd-y = kvaser_pciefd_core.o kvaser_pciefd_devlink.o`.
- Dependencies: driven by `CONFIG_CAN_KVASER_PCIEFD`.
- Integration role: shows the driver is split into a core implementation and a devlink integration unit.
- Risks: none visible here.
- Study notes: useful for locating the missing implementation files referenced by `kvaser_pciefd.h`.

## `sources/bpf-next/drivers/net/can/kvaser_pciefd/kvaser_pciefd.h`
- Purpose: shared header for the Kvaser PCIe FD driver, defining common limits, device/channel structs, driver-data hooks, and devlink registration APIs.
- Important symbols/configuration: constants cap channels/DMA buffers/TX count; `struct kvaser_pciefd_address_offset` and `struct kvaser_pciefd_irq_mask` abstract board-specific register/IRQ layout; `struct kvaser_pciefd_dev_ops` allows per-device DMA map programming; `struct kvaser_pciefd_can` extends `can_priv` with devlink port, MMIO state, completion objects, BEC polling timer, and TX command/ack tracking.
- Dependencies: Linux CAN core, PCI, completions, timers, spinlocks, and `net/devlink.h`.
- Integration role: defines the contract expected by `kvaser_pciefd_core.o` and `kvaser_pciefd_devlink.o`; the top-level `struct kvaser_pciefd` owns PCI/MMIO/DMA/global clock information and an array of per-channel `kvaser_pciefd_can`.
- Risks: state split between global device and per-channel objects implies synchronization requirements not shown here; the presence of command sequencing, `ack_idx`, flush/start completions, and periodic BEC polling indicates asynchronous firmware/device interactions that are likely easy to race.
- Study notes: without the `.c` files, this header is mainly valuable for understanding object layout and the devlink/channel model.
