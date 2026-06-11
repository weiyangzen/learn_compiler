## `sources/bpf-next/drivers/net/can/sja1000/sja1000.c`
- Core SocketCAN driver logic for Philips/NXP SJA1000-class controllers: defines shared bittiming limits, mode transitions (`set_reset_mode()`, `set_normal_mode()`, `sja1000_start()`), frame TX/RX (`sja1000_start_xmit()`, `sja1000_rx()`), error/IRQ handling (`sja1000_err()`, `sja1000_interrupt()`), and netdev lifecycle/exported helpers (`alloc_sja1000dev()`, `register_sja1000dev()`). Depends on `struct sja1000_priv` callbacks from bus-specific frontends plus CAN core helpers like `open_candev()`, echo skb handling, and state transitions.
- Risks/study notes: command register writes are explicitly serialized via `cmdreg_lock`; `sja1000_probe_chip()` uses inverted success semantics (`-1` means present, `0` means absent), which is easy to misuse; interrupt loop is capped by `SJA1000_MAX_IRQ`; overrun can escalate to threaded reset via `SJA1000_QUIRK_RESET_ON_OVERRUN`; acceptance filter is hardwired here to “accept all”.

## `sources/bpf-next/drivers/net/can/sja1000/sja1000.h`
- Shared ABI/header for SJA1000-family frontends: register offsets, bit masks, IRQ/status/ECC definitions, quirk flags, `SJA1000_ECHO_SKB_MAX`, `SJA1000_MAX_IRQ`, `struct sja1000_priv`, and exported helper prototypes used by ISA/platform/board drivers.
- Risks/study notes: `struct sja1000_priv` requires `can_priv` as first member and delegates register access/IRQ hooks to lower layers; quirk bits materially alter init/IRQ behavior (`NO_CDR_REG`, `RESET_ON_OVERRUN`, custom IRQ handler), so board code must populate them before registration-sensitive paths.

## `sources/bpf-next/drivers/net/can/sja1000/sja1000_isa.c`
- Legacy ISA/platform wrapper for up to 8 manually-parameterized devices; exposes module params for port/mem/IRQ/clock/CDR/OCR/indirect mode, maps I/O or MMIO, installs direct or indirect register accessors, fills `sja1000_priv`, then registers via `register_sja1000dev()`.
- Risks/study notes: configuration is entirely user-supplied and errors surface late at probe; indirect I/O mode is serialized by per-device `indirect_lock`; clock is halved before storing into `can.clock.freq`; init path pre-creates platform devices before registering the platform driver.

## `sources/bpf-next/drivers/net/can/sja1000/sja1000_platform.c`
- Generic platform/of frontend for SJA1000: supports 8/16/32-bit spaced register mappings, DT parsing (`reg-io-width`, `nxp,*` clock/output properties), optional clock provider usage, and SoC/board-specific hooks via `struct sja1000_of_data` (`technologic`, `renesas`).
- Risks/study notes: `sp_rzn1_init()` sets `SJA1000_QUIRK_NO_CDR_REG | SJA1000_QUIRK_RESET_ON_OVERRUN`, but `sp_probe()` checks `priv->flags` for `IRQF_ONESHOT` before calling the OF init hook, so the overrun-reset quirk does not influence IRQ flags at that point; DT defaults are opinionated (`SP_CAN_CLOCK`, normal output mode, pulldown TX config, clock-out disabled, comparator bypass enabled).

## `sources/bpf-next/drivers/net/can/sja1000/tscan1.c`
- Board-specific ISA driver for Technologic Systems TS-CAN1 PC104 cards: probes PLD signature/jumper state, derives IRQ from board jumpers, picks the first free working SJA1000 I/O window from a fixed table, enables the PLD mapping, and then reuses the generic SJA1000 registration path.
- Risks/study notes: board discovery is hardware-signature based and only supports four JP1/JP2 board slots; successful SJA1000 registration is also used as the functional probe for chosen I/O address; cleanup must disable PLD-mapped SJA1000 space before releasing regions.

## `sources/bpf-next/drivers/net/can/slcan/Makefile`
- Build glue for the SLCAN line-discipline driver: `CONFIG_CAN_SLCAN` produces one `slcan.o` from `slcan-core.o` and `slcan-ethtool.o`.
- Risks/study notes: object split is purely organizational; feature surface is defined in code, not here.

## `sources/bpf-next/drivers/net/can/slcan/slcan-core.c`
- Main serial-line CAN implementation over TTY line discipline `N_SLCAN`: parses ASCII SLCAN RX (`slcan_bump_*`), encapsulates CAN frames to ASCII (`slcan_encaps()`), manages TTY-backed TX workqueues/command writes, exposes CAN netdev open/close/xmit, and binds/unbinds through `tty_ldisc_ops`.
- Risks/study notes: protocol handling is strict and mostly silent on malformed frames except stats bumps; open path uses `CAN_BITRATE_UNKNOWN` as a deliberate placeholder because SLCAN bitrates are device-command driven, not native CAN bittiming; command transmission shares the same TTY write path as data using `SLF_XCMD`; supported ctrlmodes are minimal (`LISTENONLY`, plus private ethtool flag for error reset on open).

## `sources/bpf-next/drivers/net/can/slcan/slcan-ethtool.c`
- Adds ethtool private-flag plumbing for SLCAN, currently exposing only `err-rst-on-open` and delegating state changes to `slcan_err_rst_on_open()` / `slcan_enable_err_rst_on_open()`.
- Risks/study notes: this is control-plane only; it depends on the core refusing changes while the netdev is running, so user-visible mutability is intentionally limited.

## `sources/bpf-next/drivers/net/can/slcan/slcan.h`
- Tiny shared header exposing the SLCAN ethtool ops and the helper API for the private “error reset on open” flag.
- Risks/study notes: no struct definitions live here, so the inter-file contract is intentionally narrow.

## `sources/bpf-next/drivers/net/can/softing/Kconfig`
- Kconfig for Softing CAN support: generic `CAN_SOFTING` core plus optional `CAN_SOFTING_CS` PCMCIA frontend, with explicit firmware dependency note and warning that dual-bus cards are controlled at card scope rather than independently.
- Risks/study notes: the warning is architecturally significant and matches the implementation’s shared start/stop/bus-off handling across both buses.

## `sources/bpf-next/drivers/net/can/softing/Makefile`
- Build rules for Softing support: `softing.o` aggregates `softing_main.o` and `softing_fw.o`; `softing_cs.o` is a separate frontend gated by `CONFIG_CAN_SOFTING_CS`.
- Risks/study notes: firmware loading/runtime logic and PCMCIA enumeration are intentionally decoupled.

## `sources/bpf-next/drivers/net/can/softing/softing.h`
- Core Softing internal header: defines per-netdev/card state (`softing_priv`, `softing`), exported lifecycle/firmware helpers, and the DPRAM memory map/command protocol constants used by both firmware and runtime paths.
- Risks/study notes: this file is effectively the internal device ABI; correctness depends on exact DPRAM offsets, ring sizes, and flag meanings (`CMD_*`, `RES_*`, bus-state masks), so any mismatch with card firmware would be catastrophic.

## `sources/bpf-next/drivers/net/can/softing/softing_cs.c`
- PCMCIA frontend that matches manufacturer/product IDs, configures card memory windows, wraps the card as a platform device with `softing_platform_data`, and delegates all actual CAN behavior to the generic Softing platform driver.
- Risks/study notes: firmware names and hardware characteristics are table-driven in `softingcs_platform_data`; generation 1 vs 2 changes memory window width and IRQ callback availability; cleanup order matters because the platform device owns the deeper driver stack.

## `sources/bpf-next/drivers/net/can/softing/softing_fw.c`
- Firmware/DPRAM control plane for Softing cards: parses “Structured Binary Format” records, loads boot/loader/app images into DPRAM, verifies readback/checksums, issues bootloader/function commands, powers on the card, resets CAN, and converts device timestamps to `ktime_t`.
- Risks/study notes: firmware parsing is manual and alignment/endian conscious; load paths do synchronous polling with timeouts and signal interruption; `softing_startstop()` reinitializes both buses together and currently hard-disables hardware error-frame enablement with `if (0 && error_reporting)`, so berr reporting support is intentionally incomplete.

## `sources/bpf-next/drivers/net/can/softing/softing_main.c`
- Main Softing runtime driver: boots/shuts down the card, allocates per-bus CAN netdevs, implements TX via DPRAM FIFO and echo tracking, drains RX/ACK/error events from DPRAM in threaded IRQ context, exposes sysfs for card/netdev attributes, and integrates with CAN restart/start-stop semantics.
- Risks/study notes: bus control is card-global, so opening/stopping one interface can tear down and rebuild the other; TX queueing is bounded by both card-wide and per-netdev pending counters; error-state mapping is firmware-protocol driven; sysfs `output` is writable only while the interface is down.

## `sources/bpf-next/drivers/net/can/softing/softing_platform.h`
- Shared platform-data contract for Softing frontends: identifies card type, frequency/bit-timing limits, DPRAM layout/firmware image metadata, and board-specific reset/IRQ toggles.
- Risks/study notes: this header is the bridge between enumerators like `softing_cs.c` and the generic driver; wrong firmware offsets/addresses would break boot irrecoverably.

## `sources/bpf-next/drivers/net/can/spi/Kconfig`
- Top-level Kconfig menu for SPI-attached CAN controllers, enabling `HI311X`, `MCP251X`, and the nested `mcp251xfd` family.
- Risks/study notes: only dependency expressed here is `SPI`; controller-specific runtime needs (clock/regulators/GPIO) are left to each driver.

## `sources/bpf-next/drivers/net/can/spi/Makefile`
- Build manifest for SPI CAN drivers: `hi311x.o`, `mcp251x.o`, and always-descended `mcp251xfd/` subdirectory.
- Risks/study notes: `mcp251xfd/` inclusion is unconditional at make level, but object emission remains config-gated inside that subtree.

## `sources/bpf-next/drivers/net/can/spi/hi311x.c`
- SPI CAN driver for Holt HI-3110: defines register protocol, frame pack/unpack for standard/extended IDs, power/clock/workqueue handling, threaded IRQ servicing, suspend/resume, and CAN netdev integration with one TX echo slot.
- Risks/study notes: TX is serialized through `tx_skb` plus workqueue because SPI may sleep; probe validates reset defaults (`STATF == 0x82`); mode-setting and reset rely on fixed oscillator delay waits; error reporting maps controller error bits into CAN error skb generation only when `BERR_REPORTING` is enabled.

## `sources/bpf-next/drivers/net/can/spi/mcp251x.c`
- SPI CAN driver for Microchip MCP2510/2515/25625: provides low-level SPI/register helpers, optional GPIO exposure for RXnBF/TXnRTS pins, frame pack/unpack, normal/sleep/wake transitions, TX workqueue and restart workqueue, threaded IRQ processing, suspend/resume, and CAN netdev registration.
- Risks/study notes: 2510 has several special-case paths (slower SPI default, explicit RX/TX register access/clears); RX overflow and bus-state handling are interrupt-driven via `CANINTF`/`EFLG`; open error unwinding is carefully structured to avoid deadlock with a possibly-blocked threaded IRQ; only classic CAN is supported here.

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/Kconfig`
- Kconfig for the newer MCP251xFD FD-CAN family, selecting `CAN_RX_OFFLOAD`, `REGMAP`, `WANT_DEV_COREDUMP`, and `GPIOLIB`, with an optional sanity-check toggle.
- Risks/study notes: `CAN_MCP251XFD_SANITY` explicitly trades runtime overhead for extra internal consistency checks.

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/Makefile`
- Object composition for the MCP251xFD driver: core, regmap/RAM/ring/tx/rx/TEF/timestamp/FIFO support, CRC16, ethtool, and optional coredump support when `CONFIG_DEV_COREDUMP` is enabled.
- Risks/study notes: the file split shows a more modular architecture than older SPI CAN drivers, especially around rings/FIFOs and diagnostics.

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-chip-fifo.c`
- FIFO/filter initialization logic for MCP251xFD chips: programs TEF, TX FIFO, RX FIFOs, and RX filter-to-FIFO bindings using regmap writes and ring metadata (`fifo_nr`, `obj_num`, payload size).
- Risks/study notes: RX overflow interrupts are deliberately enabled on every RX FIFO to catch MAB overflow conditions; payload size is switched between 8-byte classic CAN and 64-byte FD mode; one-shot vs unlimited retransmit maps directly from `CAN_CTRLMODE_ONE_SHOT` into hardware `TXAT` policy.
