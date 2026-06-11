## `sources/bpf-next/drivers/net/can/rcar/rcar_can.c`
Purpose: Classical Renesas R-Car CAN controller platform driver using FIFO mailbox mode only, integrating with SocketCAN, NAPI RX polling, runtime PM, and platform/of matching.

Important symbols/configuration:
- `struct rcar_can_regs` and `struct rcar_can_priv` define the MMIO layout and per-netdev state.
- Bittiming is constrained by `rcar_can_bittiming_const`; register packing is done in `rcar_can_set_bittiming()`.
- FIFO topology is fixed: RX mailbox 60, TX mailbox 56, depth 4.
- Device tree property `renesas,can-clock-select` chooses `clkp1`, `clkp2`, or external `can_clk`.
- Interrupt bits are split across controller interrupt registers (`ier/isr`) and error registers (`eier/eifr/ecsr`).

Dependencies:
- Linux CAN core (`alloc_candev`, `open_candev`, `can_bus_off`, echo skb helpers).
- NAPI for RX (`rcar_can_rx_poll()`), runtime PM, common clock framework, OF platform probing.

Integration role:
- `probe()` allocates/registers the CAN netdev and wires PM/NAPI.
- `open()/close()` manage PM, clock, IRQ, and controller start/stop.
- `start_xmit()` writes directly into the TX FIFO mailbox window and advances `tfpcr`.
- IRQ top half handles TX completion, error propagation, and RX interrupt deferral to NAPI.

Risks:
- Mode transitions poll `STR_RSTST` with bounded busy loops but do not fail on timeout; state may silently diverge from hardware.
- TX queue accounting assumes FIFO occupancy via `TFUST`; mismatch could stall or overrun echo bookkeeping.
- Register endianness/width caveat in `rcar_can_set_bittiming()` is hardware-specific and easy to break if refactored.
- Error clearing uses inverted bit writes (`writeb((u8)~flag, ...)`), which is hardware-convention dependent.

Study notes:
- Read `rcar_can_start()` and `rcar_can_error()` first; they encode most hardware programming assumptions.
- The driver is classical CAN only and supports only `CAN_CTRLMODE_BERR_REPORTING`.
- Suspend/resume reuses full restart logic rather than preserving partial controller state.

## `sources/bpf-next/drivers/net/can/rcar/rcar_canfd.c`
Purpose: Renesas R-Car CAN FD driver supporting both CAN FD mode and classical-only mode across several SoC generations with significant register-map and feature variation.

Important symbols/configuration:
- `struct rcar_canfd_global` holds controller-wide resources; `struct rcar_canfd_channel` represents each netdev/channel.
- `struct rcar_canfd_hw_info` abstracts SoC differences: register offsets, bit shifts, channel count, IRQ topology, clock post-divider, shared register behavior.
- OF properties:
  - `renesas,no-can-fd` forces classical-only mode.
  - `renesas,fd-only` requests FD-only behavior when supported.
- FIFO allocation is fixed by convention: one global RX FIFO per channel (`channel + 0`), one per-channel Common FIFO index 0 for TX.
- Acceptance filtering is minimal: one “accept all” AFL rule per channel.

Dependencies:
- SocketCAN core including FD/TDC support.
- OF child nodes enumerate enabled channels and optional PHY/transceiver handles.
- Reset controller, clocks, NAPI, shared or split IRQs depending on hardware info.

Integration role:
- `probe()` builds global state, selects SoC descriptor from `of_match`, initializes clocks/resets/IRQs, then registers one CAN netdev per enabled DT child channel.
- `rcar_canfd_global_init()` performs controller-wide reset/config/FIFO/AFL/global interrupt setup and global mode transition.
- `rcar_canfd_channel_probe()` binds per-channel netdev ops, bittiming/TDC constants, NAPI, and optional transceiver.
- RX uses global RX FIFO interrupts plus per-channel NAPI; TX uses common FIFO with echo skb ring depth 8.

Risks:
- Complex mode matrix: `fdmode`, `fd_only_mode`, `shared_can_regs`, and `ch_interface_mode` interact in reset and register-selection paths.
- Acceptance rules are deliberately broad; all filtering is effectively disabled.
- Error handling mixes global and per-channel sources; understanding which interrupts are shared vs split depends on `hw_info`.
- Suspend/resume closes/reopens channels and reinitializes global state; partial failures can leave some channels reopened and others not.
- TX queue accounting depends on `CFSTS_CFMC`; races are mitigated with `tx_lock` but only around part of the producer/consumer state.

Study notes:
- Start with `hw_info` tables and register macros; most control flow branches key off them.
- `rcar_canfd_reset_controller()`, `rcar_canfd_set_bittiming()`, and the IRQ handlers capture the core hardware model.
- This file embeds both controller-global orchestration and per-netdev logic; it is not split by concern.

## `sources/bpf-next/drivers/net/can/rockchip/Kconfig`
Purpose: Kconfig entry enabling the Rockchip CAN-FD driver.

Important symbols/configuration:
- `CONFIG_CAN_ROCKCHIP_CANFD` is tristate.
- Depends on `OF` and `ARCH_ROCKCHIP || COMPILE_TEST`.
- Selects `CAN_RX_OFFLOAD`, matching the implementation’s manual RX offload path.

Dependencies:
- Device-tree based systems only.
- Build-time dependency on CAN RX offload infrastructure.

Integration role:
- Gates compilation of the Rockchip multi-object driver.

Risks:
- No explicit dependency on runtime PM or clocks because those are generic kernel services, but the driver assumes them at runtime.

Study notes:
- The `select CAN_RX_OFFLOAD` line is the key hint for how RX is structured in code.

## `sources/bpf-next/drivers/net/can/rockchip/Makefile`
Purpose: Build composition for the Rockchip CAN-FD driver.

Important symbols/configuration:
- Produces `rockchip_canfd.o` from `-core`, `-ethtool`, `-rx`, `-timestamp`, and `-tx`.

Dependencies:
- Tied to `CONFIG_CAN_ROCKCHIP_CANFD`.

Integration role:
- Shows the driver is intentionally split by function: probe/core, RX path, TX path, timestamping, ethtool stats.

Risks:
- Cross-file invariants are important; shared state lives in `rockchip_canfd.h`.

Study notes:
- Use this file as the roadmap for reading order after the header.

## `sources/bpf-next/drivers/net/can/rockchip/rockchip_canfd-core.c`
Purpose: Main Rockchip CAN-FD platform driver implementing probing, lifecycle, runtime PM, controller state/error handling, IRQ dispatch, and bittiming programming.

Important symbols/configuration:
- `rkcanfd_devtype_data_*` describe supported RK3568 variants and errata quirk bitmaps.
- `rkcanfd_bittiming_const` and `rkcanfd_data_bittiming_const` double the documented BRP values to account for controller clocking formula.
- `rkcanfd_chip_start()/stop()` encapsulate hardware init/reset/interrupt mask programming.
- `rkcanfd_get_berr_counter_corrected()` maintains software-corrected error counters because hardware can transiently report both as zero.
- IRQ flow: `rkcanfd_irq()` acks first, then dispatches RX, error, state, and FIFO overflow handling; RX completion is finished through CAN RX offload.

Dependencies:
- SocketCAN FD support, CAN RX offload, runtime PM, bulk clocks, reset controller, OF match data.
- Other local objects: RX/TX/timestamp/ethtool helpers via the shared header.

Integration role:
- `probe()` allocates the netdev/private state, maps resources, resolves quirks, registers offload, and registers the CAN device.
- `open()/stop()` bridge network lifecycle to PM and hardware start/stop.
- Error paths queue error skbs through RX offload, preserving timestamps.

Risks:
- Many quirks are not just annotations; logic depends on them for correctness, especially errata 5, 6, 12, and CAN-FD-broken gating.
- `rkcanfd_set_bittiming()` auto-computes TDC offset from clock/bitrate; this is heuristic rather than board-calibrated.
- RX and TX completion semantics are entangled with self-reception (`RXSTX_MODE`) to work around erratum 6.
- The IRQ handler logs unexpected interrupt bits but otherwise continues; latent unsupported interrupt causes may be easy to miss.

Study notes:
- Read `rockchip_canfd.h` first, then this file, then `-rx.c` and `-tx.c`.
- The driver is heavily errata-driven; comments are part of the implementation contract.

## `sources/bpf-next/drivers/net/can/rockchip/rockchip_canfd-ethtool.c`
Purpose: Exposes custom ethtool statistics for Rockchip errata-related anomalies and hardware timestamp support metadata.

Important symbols/configuration:
- Stats keys:
  - `rx_fifo_empty_errors`
  - `tx_extended_as_standard_errors`
- Uses `u64_stats_sync` for lockless stats reads.
- `get_ts_info = can_ethtool_op_get_ts_info_hwts` advertises hardware timestamp capability.

Dependencies:
- `struct rkcanfd_stats` in the shared header.
- Linux ethtool ops and per-CPU-safe `u64_stats` API.

Integration role:
- Initialized from `rkcanfd_ethtool_init()` during registration.
- Surfaces counters incremented in RX erratum 5 handling and TX/RXSTX erratum 6 handling.

Risks:
- Only two custom stats are exported; many other anomalous behaviors remain visible only via logs or generic netdev/CAN stats.

Study notes:
- This file documents which quirks the authors considered worth long-term observability.

## `sources/bpf-next/drivers/net/can/rockchip/rockchip_canfd-rx.c`
Purpose: Rockchip RX path, including FIFO decode, CAN/CAN-FD frame reconstruction, RX offload queueing, and self-reception-based TX completion/erratum handling.

Important symbols/configuration:
- `rkcanfd_fifo_header_to_cfd_header()` converts FIFO metadata into a `canfd_frame`.
- `rkcanfd_rxstx_filter()` detects self-received TX frames and uses them to complete TX or detect erratum 6 (extended frame mangled into standard frame).
- `rkcanfd_fifo_header_empty()` implements erratum 5 empty-FIFO detection heuristic.
- `rkcanfd_handle_rx_int()` drains the RX FIFO until `RX_FIFO_CNT` reaches zero.

Dependencies:
- Shared TX helpers (`rkcanfd_handle_tx_done_one()`, `rkcanfd_xmit_retry()`), shared timestamping, CAN RX offload.
- `memcmp`, netdev queue helpers, echo skb ring.

Integration role:
- Called from the core IRQ handler on `RX_FINISH_INT`.
- Queues data and error frames with hardware timestamps into RX offload rather than direct `netif_receive_skb()`.

Risks:
- The RX path doubles as TX completion for erratum 6 systems; disabling self-reception semantics would break correctness.
- Raw data is read into stack `canfd_frame` storage before skb allocation; header/data decoding must stay consistent with hardware layout.
- Standard-mode operation explicitly drops CAN-FD frames if FD mode is not enabled.

Study notes:
- The most hardware-specific logic lives here, especially the workarounds.
- Compare `rkcanfd_can_frame_header_equal()` and `_data_equal()` with TX formatting in `-tx.c`.

## `sources/bpf-next/drivers/net/can/rockchip/rockchip_canfd-timestamp.c`
Purpose: Maintains a hardware timestamp counter as a Linux `timecounter` and stamps RX/TX/error skbs.

Important symbols/configuration:
- `rkcanfd_timestamp_init()` programs the hardware prescaler and computes cyclecounter mult/shift.
- `rkcanfd_timestamp_work()` periodically reads the timecounter to avoid missing 32-bit wraparound.
- `rkcanfd_skb_set_timestamp()` converts raw controller timestamps into `skb_shared_hwtstamps`.

Dependencies:
- Linux `cyclecounter`/`timecounter`, delayed work, `ktime_get_real_ns()`.

Integration role:
- Started/stopped with controller lifecycle in core.
- Used by RX/TX/error paths for hardware timestamp propagation.

Risks:
- Poll interval derives from clock and bitrate assumptions; incorrect divider/rate assumptions would degrade timestamp continuity.
- Timestamp domain is real time (`ktime_get_real_ns`), not monotonic.

Study notes:
- This is infrastructure, but it is essential to understand why IRQ and RX paths pass raw `u32` timestamps around.

## `sources/bpf-next/drivers/net/can/rockchip/rockchip_canfd-tx.c`
Purpose: Rockchip TX formatting, queue management, retry handling, and TX completion accounting.

Important symbols/configuration:
- `rkcanfd_get_effective_tx_free()` returns zero when erratum 6 plus pending extended frame requires conservative queue blocking.
- `rkcanfd_start_xmit_write_cmd()` wraps command writes with erratum 12 workaround.
- `rkcanfd_start_xmit()` formats CAN/CAN-FD frame info and writes payload into TX registers.
- `rkcanfd_handle_tx_done_one()` performs timestamped echo completion and decrements corrected software TX error counter.

Dependencies:
- Shared header queue helpers, offload echo timestamp retrieval, netdev subqueue helpers.

Integration role:
- Registered as `.ndo_start_xmit`.
- Cooperates with RX self-reception filtering for some completion cases.

Risks:
- Uses direct `*(u32 *)(cfd->data + i)` writes; alignment assumptions rely on frame layout and architecture tolerance.
- Queue free-space logic is intentionally distorted by erratum 6 to avoid corruption, affecting throughput.

Study notes:
- Read together with RX erratum handling; neither side is fully understandable in isolation.

## `sources/bpf-next/drivers/net/can/rockchip/rockchip_canfd.h`
Purpose: Shared register definitions, quirk documentation, private structs, inline MMIO helpers, and internal APIs for the Rockchip CAN-FD driver.

Important symbols/configuration:
- Exhaustive register/bitfield definitions for classic and FD paths.
- Quirk flags `RKCANFD_QUIRK_*` with detailed comments documenting hardware errata and intended workarounds.
- `struct rkcanfd_priv` carries CAN core state, RX offload, timestamps, corrected error counters, clock/reset handles, and custom stats.
- TX ring depth is fixed at 2 (`RKCANFD_TXFIFO_DEPTH`).

Dependencies:
- CAN core, CAN RX offload, timecounter, reset/clk APIs, u64 stats.

Integration role:
- Defines the interface among the split compilation units.
- Encodes most driver invariants, especially around errata behavior and queue accounting.

Risks:
- One visible register definition looks suspicious: `RKCANFD_REG_FD_RXDATA6` duplicates offset `0x320`, which matches `RXDATA5`; if not intentional, that is an ABI bug in register map constants.
- Quirk comments describe known broken CAN-FD reception conditions; supported feature bits in core must be read alongside these caveats.

Study notes:
- This header is unusually important because the errata comments explain why later code is structured the way it is.

## `sources/bpf-next/drivers/net/can/sja1000/Kconfig`
Purpose: Menu and per-board config options for SJA1000-based CAN drivers.

Important symbols/configuration:
- `menuconfig CAN_SJA1000` is the umbrella.
- Individual transport/board drivers: EMS PCI/PCMCIA, Fintek F81601, Kvaser PCI, PEAK PCI/PCMCIA, generic PLX, ISA, platform, TS-CAN1.
- Dependencies vary by bus type (`PCI`, `PCMCIA`, `HAS_IOPORT`, `HAS_IOMEM`, `COMPILE_TEST`, etc.).

Dependencies:
- Generic SJA1000 core plus bus/framework-specific subsystems.

Integration role:
- Establishes the driver family and lets board-specific wrappers build against the common SJA1000 logic.

Risks:
- Several help texts document board assumptions but no DT/firmware abstraction; many drivers are legacy board-specific probes.

Study notes:
- Use this file to understand which following sources are thin wrappers around the common `sja1000` core.

## `sources/bpf-next/drivers/net/can/sja1000/Makefile`
Purpose: Build map for the SJA1000 driver family.

Important symbols/configuration:
- `sja1000.o` is the shared core; board drivers are separate objects selected by Kconfig.

Dependencies:
- Each object binds to its corresponding `CONFIG_CAN_*`.

Integration role:
- Confirms the files in this subset are peripheral board drivers around the generic SJA1000 implementation.

Risks:
- None in isolation; the main point is linkage structure.

Study notes:
- Helpful for separating reusable core vs bus/board glue.

## `sources/bpf-next/drivers/net/can/sja1000/ems_pci.c`
Purpose: PCI/PCIe/PC-104P board driver for EMS cards carrying one or more SJA1000 controllers behind different bridge chips.

Important symbols/configuration:
- `struct ems_pci_card` tracks bridge version, channel count, mapped config/controller BARs, and per-channel netdevs.
- Supports three hardware generations:
  - v1 via Siemens/PITA-2
  - v2 via PLX9030
  - v3 via ASIX AX99100
- Version-specific register accessors and IRQ-post handlers (`*_post_irq`) abstract bridge differences.
- `ems_pci_check_chan()` switches controller to PeliCAN mode to probe presence.

Dependencies:
- PCI core, SJA1000 core registration helpers, MMIO accessors.

Integration role:
- Detects board generation from PCI IDs/vendor.
- Maps bridge/config BARs, performs board reset/signature check, instantiates one SJA1000 netdev per detected channel.
- Uses SJA1000 shared IRQ handling via `IRQF_SHARED`.

Risks:
- Cleanup path mixes registered and unregistered channels; relies on `card->net_dev[]` ownership discipline.
- v1 signature probing is board-specific and rigid.
- Interrupt enable/ack logic is bridge-specific; regressions here would affect all channels.

Study notes:
- This is typical “bus glue” code: minimal CAN logic, mostly mapping/reset/IRQ plumbing.

## `sources/bpf-next/drivers/net/can/sja1000/ems_pcmcia.c`
Purpose: PCMCIA board driver for EMS CPC-CARD SJA1000 adapters.

Important symbols/configuration:
- `struct ems_pcmcia_card` stores channel count, mapped base, and per-channel netdevs.
- Commands `EMS_CMD_RESET`, `EMS_CMD_MAP`, `EMS_CMD_UMAP` manage card memory mapping state.
- Custom top-level IRQ handler loops over channels and repeatedly calls `sja1000_interrupt()` until quiescent.

Dependencies:
- PCMCIA core, SJA1000 core, MMIO reads/writes.

Integration role:
- `probe()` configures PCMCIA windows, enables the device, then `ems_pcmcia_add_card()` maps memory, resets/maps the card, detects channels, registers SJA1000 netdevs, and requests shared IRQ.
- Uses `SJA1000_CUSTOM_IRQ_HANDLER` because interrupt dispatch is card-level.

Risks:
- Probe helpers return `0` even on some PCMCIA setup failures after logging, which may hide binding failures.
- Uses legacy `printk()` patterns and minimal structured error reporting.
- Presence check is a fixed `0xAA55` signature.

Study notes:
- Compare with EMS PCI version: the per-channel CAN setup is similar, but IRQ aggregation is handled entirely in this file.

## `sources/bpf-next/drivers/net/can/sja1000/f81601.c`
Purpose: PCIe driver for Fintek F81601 dual-SJA1000 controller.

Important symbols/configuration:
- Module params:
  - `internal_clk` default true, uses 24 MHz internal clock.
  - `external_clk` used if internal clock disabled.
- `F81601_DECODE_REG` configures I/O/memory/config mode and channel enable bits.
- `F81601_TRAP_REG` reveals whether CAN2 is physically present.
- Writes are serialized by `card->lock` and flushed with a dummy read.

Dependencies:
- PCI managed resource APIs (`pcim_*`, `devm_*`), SJA1000 core.

Integration role:
- Configures decode/clock source through PCI config space, maps BAR0, detects whether one or two channels exist, allocates/registers SJA1000 netdevs.

Risks:
- External clock is fully trust-based; no validation for zero or unreasonable frequency.
- Removal only unregisters/free devices; mapping/reset are managed, but there is no explicit disable path.
- Per-channel probe does not test presence beyond strap bit and successful registration.

Study notes:
- Simpler than the bridge-based drivers; most hardware control is through PCI config registers.

## `sources/bpf-next/drivers/net/can/sja1000/kvaser_pci.c`
Purpose: PCI driver for Kvaser PCIcan-family boards with up to four SJA1000 channels.

Important symbols/configuration:
- `struct kvaser_pci` combines per-card shared resources with a master/slave channel arrangement.
- Uses AMCC S5920 config registers for interrupt enable and passive-mode setup.
- `number_of_sja1000_chip()` probes present channels by asserting reset and reading `MOD_RM`.

Dependencies:
- PCI core, SJA1000 core, MMIO.

Integration role:
- Maps three BARs: S5920 config, Xilinx board-wide area, and channel register area.
- Adds channel 0 as the master device, then links additional channel netdevs through `slave_dev[]`.
- Removal tears down all channels from the master’s private board structure.

Risks:
- Resource ownership is anchored to channel 0/master; partial probe failures must preserve that invariant.
- Board interrupt enable/disable is not per-channel, so channel teardown ordering matters.

Study notes:
- This file uses a “master netdev owns the board” pattern rather than a separate card object allocation.

## `sources/bpf-next/drivers/net/can/sja1000/peak_pci.c`
Purpose: PCI/PCIe/miniPCI/cPCI/ExpressCard driver for PEAK-System SJA1000 boards, including optional ExpressCard LED control over a GPIO-bitbanged I2C bus.

Important symbols/configuration:
- `struct peak_pci_chan` stores per-channel config base, interrupt ack mask, previous device link, and optional ExpressCard LED card pointer.
- `peak_pci_icr_masks[]` maps channel number to PITA interrupt status bits.
- PCI ID table covers multiple PEAK product variants; `driver_data` carries product name.
- ExpressCard-only support under `CONFIG_CAN_PEAK_PCIEC` adds:
  - `struct peak_pciec_card`
  - GPIO/I2C emulation over PITA
  - PCA9553 LED driver and delayed work
  - overloaded `write_reg` to drive LEDs from controller mode transitions.

Dependencies:
- PCI core, SJA1000 core, optionally I2C/i2c-algo-bit.

Integration role:
- Determines channel count from subsystem ID, maps common/config BARs, toggles reset/mux GPIO, allocates one SJA1000 netdev per channel, links them as a reverse chain through `prev_dev`, then enables interrupts.
- Optional ExpressCard path initializes LEDs before `register_sja1000dev()`.

Risks:
- Complex cleanup across chained devices and optional ExpressCard shared resources.
- Interrupt ack is fast-path optimized via cached `icr_mask`; incorrect mask breaks only specific channels.
- LED-control hook overloads register writes to `SJA1000_MOD`; any alternate mode transitions may bypass intended LED behavior.

Study notes:
- Separate the generic PEAK PCI path from the ExpressCard block; the latter is a substantial side subsystem.

## `sources/bpf-next/drivers/net/can/sja1000/peak_pcmcia.c`
Purpose: PCMCIA driver for PEAK-System PCAN-PC cards with per-channel LEDs and EEPROM-controlled CAN connector power.

Important symbols/configuration:
- `struct pcan_pccard` owns channel list, cached `ccr`, firmware version, mapped IO, and a LED timer.
- Common-area registers (`PCC_CCR`, `PCC_CSR`, SPI registers, FW version registers) are card-specific.
- LED states are encoded inside `CCR`; `pcan_write_canreg()` hooks mode writes to adjust LED state.
- EEPROM SPI helper `pcan_write_eeprom()` is used to switch CAN connector power on/off.

Dependencies:
- PCMCIA core, SJA1000 core, timer API, IO-mapped register access.

Integration role:
- `probe()` configures IO resources, maps port space, reads FW version, detects channels, registers SJA1000 netdevs, starts LED timer infrastructure, requests shared IRQ, and powers connectors.
- Uses card-level ISR that loops over channels and calls `sja1000_interrupt()`.

Risks:
- EEPROM writes are synchronous/polled and can fail, leaving connector power state inconsistent.
- Presence checking during ISR depends on firmware version registers staying readable.
- Probe continues after `pcan_add_channels(card)` without checking its returned `err`; success is inferred only from `chan_count`.

Study notes:
- This is another board-management-heavy wrapper; CAN logic is almost entirely delegated to `sja1000`.

## `sources/bpf-next/drivers/net/can/sja1000/plx_pci.c`
Purpose: Generic PLX90xx/PEX8311 bridge-based PCI driver covering many vendor-specific SJA1000 boards through data-driven BAR/channel/reset mappings.

Important symbols/configuration:
- `struct plx_pci_card_info` is the key abstraction: board name, channel count, CAN clock/OCR/CDR, config BAR mapping, per-channel BAR/offset/size mappings, and reset callback.
- Many static card descriptors cover Adlink, esd, IXXAT, Marathon, TEWS, CTI, Elcus, MOXA, and ASEM boards.
- Reset helpers differ for PLX9030/9050/9052, PLX9056/PEX8311, Marathon variants, and ASEM raw board.
- `plx_pci_check_sja1000()` validates both BasicCAN reset state and PeliCAN transition state.

Dependencies:
- PCI core, SJA1000 core, MMIO.

Integration role:
- PCI ID table binds each board to a `plx_pci_card_info`.
- `plx_pci_add_card()` maps shared config space, performs board-specific reset, maps each channel BAR, probes/registers channels, then enables bridge interrupt routing.

Risks:
- Highly table-driven; incorrect BAR/offset metadata is fatal and may be hard to diagnose.
- Cleanup unmaps `priv->reg_base` directly even though it may include an added offset into an iomap result; this assumes `pci_iomap()` return and stored pointer are equivalent for unmapping, which is fragile.
- Several reset paths remap BARs transiently and depend on board-specific timing.

Study notes:
- The descriptor tables are the real heart of this file; the procedural code is mostly generic around them.
