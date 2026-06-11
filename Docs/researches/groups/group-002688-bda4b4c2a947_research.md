## `sources/bpf-next/drivers/net/mctp/mctp-i2c.c`
Purpose: MCTP-over-SMBus/I2C transport driver that creates one MCTP `net_device` per eligible I2C adapter, while sharing a single slave `i2c_client` per root adapter/mux tree. It bridges I2C slave events into RX skbs and serializes TX through a per-netdev kernel thread.

Important symbols/config: `MCTP_I2C_MAXBLOCK/MAXMTU/MINMTU/BUFSZ`, `MCTP_I2C_COMMANDCODE`, `MCTP_I2C_TX_WORK_LEN/TX_QUEUE_LEN`, DT property `mctp-controller`; core structs are `mctp_i2c_dev`, `mctp_i2c_client`, and wire header `mctp_i2c_hdr`. Flow state is tracked via `key->dev_flow_state` with `NEW/ACTIVE/INVALID` values to keep I2C bus locks across request/response flows.

Dependencies/integration: Uses Linux I2C slave APIs (`i2c_slave_register`, `__i2c_transfer`, mux-root lookup), MCTP core (`mctp_register_netdev`, `mctp_sk_key`, `SKB_EXT_MCTP`), and netdev ops/header ops. Bus notifiers dynamically add/remove netdevs when adapters with `mctp-controller` appear or disappear.

Risks: Locking is subtle: `driver_clients_lock`, `sel_lock`, per-device `lock`, nested I2C bus locking, and async TX thread/flow release coordination. RX acceptance depends on `allow_rx` plus `rx_done` completion during unregister, so teardown races are carefully managed. Error handling intentionally leaks client state if `i2c_slave_unregister()` fails. Study notes: follow lifecycle through `probe -> new_client -> add_netdev`, and flow ownership through `mctp_i2c_get_tx_flow_state`, `mctp_i2c_xmit`, `mctp_i2c_release_flow`.

## `sources/bpf-next/drivers/net/mctp/mctp-i3c.c`
Purpose: MCTP-over-I3C transport binding using a bus-level `net_device` plus per-endpoint `i3c_device` objects. RX is interrupt-driven through IBI; TX is single-queued through a kernel thread.

Important symbols/config: `MCTP_I3C_MAXBUF`, `PID_SIZE`, `MCTP_I3C_MINMTU/MAXMTU`, `I3C_MDB_MCTP`, `I3C_DCR_MCTP`, OF property `mctp-controller`. `mctp_i3c_internal_hdr` is an internal synthetic L2 header carrying 48-bit provisioned IDs for routing TX requests.

Dependencies/integration: Uses I3C core (`i3c_device_request_ibi`, `i3c_device_do_xfers`, bus notifiers, `i3c_for_each_bus_locked`) and MCTP core registration with `MCTP_PHYS_BINDING_I3C`. Bus discovery is split: controller buses come from notifier/property matching, while endpoints bind via `I3C_CLASS(I3C_DCR_MCTP, NULL)`.

Risks: Only IBI mode is supported; no polling fallback. TX queue depth is effectively one skb (`tx_skb`), so backpressure is aggressive. PID-based addressing is internal-only and hidden behind header ops; readers need to understand that `hard_header_len` is not on-wire. Study notes: read `mctp_i3c_bus_add`, `mctp_i3c_setup`, `mctp_i3c_read`, and `mctp_i3c_xmit` together.

## `sources/bpf-next/drivers/net/mctp/mctp-serial.c`
Purpose: MCTP-over-serial implementation using tty line discipline `N_MCTP`, with DSP0253 framing, byte escaping, CRC-CCITT FCS, and a small RX/TX state machine.

Important symbols/config: Fixed `MCTP_SERIAL_MTU` 68, framed MTU `MCTP_SERIAL_FRAME_MTU`, framing bytes `BYTE_FRAME`/`BYTE_ESC`, `enum mctp_serial_state`, and `struct mctp_serial`. TX is scheduled on workqueue via `tx_work`; RX is parsed byte-by-byte in `mctp_serial_push`.

Dependencies/integration: Hooks into tty line discipline ops (`open`, `close`, `receive_buf`, `write_wakeup`) and registers a standard MCTP netdev with `MCTP_PHYS_BINDING_SERIAL`. KUnit tests under `CONFIG_MCTP_SERIAL_TEST` exercise `next_chunk_len()` escaping/chunking behavior.

Risks: TX assumes a single outstanding frame and warns if `txstate != STATE_IDLE`; partial tty writes are handled but state transitions are easy to break. RX does not consume tty flag bytes and treats malformed framing by dropping into `STATE_ERR` until next frame delimiter. Study notes: the KUnit table is the quickest way to understand escaping rules; then inspect `mctp_serial_tx_work` and the header/data/trailer RX helpers.

## `sources/bpf-next/drivers/net/mctp/mctp-usb.c`
Purpose: MCTP-over-USB driver for DSP0283 devices, mapping a USB interface to one MCTP netdev and using bulk URBs for both directions.

Important symbols/config: `struct mctp_usb`, `struct mctp_usb_hdr` from `<linux/usb/mctp-usb.h>`, `MCTP_USB_XFER_SIZE`, `MCTP_USB_MTU_MIN/MAX`, and delayed RX retry `RX_RETRY_DELAY`. TX prepends the transport header (`id`, `len`) and submits a shared `tx_urb`; RX parses one or more framed packets from a USB transfer buffer.

Dependencies/integration: Uses USB bulk endpoints discovered by `usb_find_common_endpoints`, netdev per-cpu dstats (`NETDEV_PCPU_STAT_DSTATS`), and MCTP netdev registration with `MCTP_PHYS_BINDING_USB`. Queue open/stop drives URB lifetime.

Risks: Only one TX URB and one RX URB exist, so device/stack must tolerate serialized traffic. RX reparses possibly multiple packets via `skb_clone`, which is efficient but subtle if header validation changes. Deferred RX resubmission is required for atomic-context allocation/submit failures. Study notes: `mctp_usb_in_complete` is the core parser; `mctp_usb_start_xmit` and completion handling define TX ownership.

## `sources/bpf-next/drivers/net/mdio.c`
Purpose: Generic clause 45 MDIO helper library plus MDIO ioctl/ethtool glue for PHY-capable drivers.

Important symbols/config: `mdio45_probe`, `mdio_set_flag`, `mdio45_links_ok`, `mdio45_nway_restart`, `mdio45_ethtool_ksettings_get_npage`, and `mdio_mii_ioctl`. `mdio_if_info` callbacks (`mdio_read`, `mdio_write`) are the abstraction boundary.

Dependencies/integration: Shared by MAC/PHY drivers that already expose MDIO transactions. It converts low-level register state into ethtool link settings and emulates some clause 22 ioctl access atop clause 45 PHYs.

Risks: Several helpers assume working register semantics and may silently degrade on partial/odd PHY implementations. `mdio45_nway_restart()` ignores `mdio_set_flag()` failure and always returns 0 after capability check. Study notes: the ethtool helper is dense; separate it into PMA/PMD media-type decoding, AN advertisement collection, and final speed/duplex resolution.

## `sources/bpf-next/drivers/net/mdio/Kconfig`
Purpose: Build-time configuration map for MDIO core helpers, bus controllers, bridges, and MDIO mux implementations.

Important symbols/config: Enables generic helpers (`FWNODE_MDIO`, `OF_MDIO`, `ACPI_MDIO`), bus-controller drivers (`MDIO_*`), and mux frameworks (`MDIO_BUS_MUX*`). Dependency chains matter: e.g. many drivers require `OF_MDIO`, `HAS_IOMEM`, clocks, or architecture-specific symbols.

Dependencies/integration: This file controls which objects in `drivers/net/mdio/Makefile` are compiled and exposes library-style configs such as `MDIO_I2C`, `MDIO_REGMAP`, and `MDIO_CAVIUM` used by multiple drivers.

Risks/study notes: Several entries are helper-only and intentionally have no prompt text or user-facing name. Mux drivers select `MDIO_BUS_MUX`, so feature selection is layered. For repo study, use this file to map platform scope and optional subsystems before reading implementation files.

## `sources/bpf-next/drivers/net/mdio/Makefile`
Purpose: Object list for the MDIO directory, wiring `CONFIG_*` symbols to source files.

Important symbols/config: `obj-$(CONFIG_...) += ...` for helper libraries, bus controllers, and mux drivers. `mdio-cavium.o` is a shared backend selected by both `MDIO_OCTEON` and `MDIO_THUNDER`.

Dependencies/integration: Mirrors the Kconfig topology; useful for spotting library-mode components such as `mdio-i2c.o`, `mdio-regmap.o`, and shared mux core `mdio-mux.o`.

Risks/study notes: No logic, but important for understanding that some files are infrastructural rather than standalone device drivers.

## `sources/bpf-next/drivers/net/mdio/acpi_mdio.c`
Purpose: ACPI-side helper for registering an `mii_bus` and creating PHY devices from firmware children.

Important symbols/config: `__acpi_mdiobus_register()` masks out autoprobing (`phy_mask = GENMASK(31,0)`), calls `__mdiobus_register()`, binds ACPI companion data to `mdio->dev`, then walks child fwnodes and registers PHYs at `acpi_get_local_address()` results.

Dependencies/integration: Depends on generic fwnode helper `fwnode_mdiobus_register_phy()` and integrates ACPI namespace enumeration with PHYLIB bus registration.

Risks/study notes: Missing/invalid child addresses are silently skipped; absent PHYs log an error only when the helper returns `-ENODEV`. This is glue, not a bus controller.

## `sources/bpf-next/drivers/net/mdio/fwnode_mdio.c`
Purpose: Generic firmware-node helper layer for PHY registration, including optional PSE control and MII timestamper discovery.

Important symbols/config: `fwnode_mdiobus_register_phy()`, `fwnode_mdiobus_phy_device_register()`, `fwnode_find_pse_control()`, and `fwnode_find_mii_timestamper()`. Handles both ACPI and OF nodes, `broken-turn-around`, IRQ acquisition, and node ownership transfer to `phy->mdio.dev`.

Dependencies/integration: Sits between firmware description and PHYLIB core (`get_phy_device`, `phy_device_create`, `phy_device_register`, `phy_device_remove`). Also touches optional `CONFIG_PSE_CONTROLLER` and mii timestamper registration.

Risks: Mixed ownership/error paths are easy to miss: timestamper unregister, fwnode refcounts, and PHY removal/free all need to stay paired. ACPI and OF flows diverge materially. Study notes: follow the `is_acpi_node` / `is_of_node` split and the later attachment of `phy->psec` and `phy->mii_ts`.

## `sources/bpf-next/drivers/net/mdio/mdio-airoha.c`
Purpose: Platform MDIO controller driver for Airoha AN7583 with clause 22 and clause 45 support via a syscon-backed regmap.

Important symbols/config: Register field macros around a single base register, polling helper `airoha_mdio_wait_busy()`, and per-read bus reset workaround in `airoha_mdio_reset()`. DT properties used: `reg` and optional `clock-frequency`.

Dependencies/integration: Uses `device_node_to_regmap()` on the parent syscon, reset control, clock rate programming, and `devm_of_mdiobus_register()` for PHY discovery.

Risks: The explicit reset-before-read workaround is essential due to stale readback on unconnected PHYs; removing or reordering it likely breaks absent-PHY behavior. Base address comes from DT `reg` property rather than ioremap resource, so this is tightly coupled to a shared register map design.

## `sources/bpf-next/drivers/net/mdio/mdio-aspeed.c`
Purpose: ASPEED AST2600 standalone MDIO controller driver with clause 22/45 support.

Important symbols/config: Transaction encoder `aspeed_mdio_op()`, data poller `aspeed_mdio_get_data()`, control/data register field definitions, and reset control usage. Includes a read-after-write dummy read workaround to flush stale controller state.

Dependencies/integration: Standard platform MMIO/ioremap driver using `of_mdiobus_register()`. Exposes both `read_c45` and `write_c45`.

Risks/study notes: The stale-data workaround is non-obvious but central. The probe deasserts reset and remove reasserts it, so suspend-like semantics are encoded in lifecycle rather than PM ops.

## `sources/bpf-next/drivers/net/mdio/mdio-bcm-iproc.c`
Purpose: Broadcom iProc MDIO controller for clause 22 accesses.

Important symbols/config: `iproc_mdio_wait_for_idle()`, `iproc_mdio_config_clk()`, and command formatting in `MII_CTRL`/`MII_DATA` registers. Fixed clock divider `IPROC_GPHY_MDCDIV` is programmed at probe and resume.

Dependencies/integration: Simple MMIO platform driver using `mdiobus_alloc()` + `of_mdiobus_register()`. PM resume reinitializes the controller clock programming.

Risks/study notes: No clause 45 support. Poll timeout is implemented as repeated 1–2 ms sleeps up to ~1 s, so failures are slow. Manual `mdiobus_alloc/free` means error/unwind paths matter.

## `sources/bpf-next/drivers/net/mdio/mdio-bcm-unimac.c`
Purpose: Broadcom UniMAC MDIO controller with configurable wait function, optional clock tuning, and a PHY-first-transaction workaround.

Important symbols/config: `unimac_mdio_read/write`, `unimac_mdio_poll`, `unimac_mdio_reset`, and `unimac_mdio_clk_set`. Platform data can override bus name, wait function, PHY mask, and clock; DT can request `clock-frequency`.

Dependencies/integration: Often embedded inside MAC register space, hence plain `devm_ioremap()` instead of resource helpers. Registers via `of_mdiobus_register()`, supports PM resume by restoring divider.

Risks: The reset hook’s dummy BMSR reads are a hardware quirk workaround for integrated BCM7xxx PHYs; skipping it can make PHY enumeration fail. Endianness handling is architecture-conditional and easy to overlook.

## `sources/bpf-next/drivers/net/mdio/mdio-bitbang.c`
Purpose: Generic software MDIO implementation over caller-provided pin operations, supporting clause 22 and clause 45.

Important symbols/config: Timing constants `MDIO_DELAY`, `MDIO_READ_DELAY`; command encoders `mdiobb_cmd` and `mdiobb_cmd_addr`; exported helpers `mdiobb_read/write_c22/c45`; allocator `alloc_mdio_bitbang()`.

Dependencies/integration: Consumed by GPIO-based and other custom bitbang buses through `mdiobb_ctrl`/`mdiobb_ops`. It allocates a normal `mii_bus` and pins module ownership through `__module_get/put`.

Risks/study notes: Turnaround handling respects `phy_ignore_ta_mask`, which is important for broken PHYs. Timing is hard-coded with nanodelays; portability depends on callers providing sane GPIO ops. This is the core abstraction behind `mdio-gpio.c`.

## `sources/bpf-next/drivers/net/mdio/mdio-cavium.c`
Purpose: Shared clause 22/45 transaction backend for Cavium/Octeon/Thunder MDIO controllers.

Important symbols/config: Mode switcher `cavium_mdiobus_set_mode()`, C45 address phase `cavium_mdiobus_c45_addr()`, and read/write helpers using `SMI_*` unions from the header. Timeouts are manual decrement loops around CSR polling.

Dependencies/integration: Paired with `mdio-cavium.h` register definitions and used by platform-specific wrappers like `mdio-octeon.c`.

Risks/study notes: Uses `__delay(1000)` rather than sleep/poll helpers, so timing assumptions are architecture-specific. Read success depends on hardware `val` bits, returning `-EIO` otherwise.

## `sources/bpf-next/drivers/net/mdio/mdio-cavium.h`
Purpose: Shared register/bitfield definitions and MMIO access wrappers for Cavium MDIO drivers.

Important symbols/config: `enum cavium_mdiobus_mode`, register offsets `SMI_CMD/WR_DAT/RD_DAT/CLK/EN`, unions `cvmx_smix_*`, and `struct cavium_mdiobus`. The `OCT_MDIO_BITFIELD_FIELD` macro handles host endianness layout for union bitfields.

Dependencies/integration: Abstracts `writeq/readq` vs Octeon-specific CSR accessors depending on `CONFIG_CAVIUM_OCTEON_SOC`; provides prototypes for the shared transaction functions.

Risks/study notes: This header is ABI-relevant for in-driver register layout. The bitfield-union approach is compact but fragile if register docs or compiler packing assumptions change.

## `sources/bpf-next/drivers/net/mdio/mdio-gpio.c`
Purpose: GPIO-backed MDIO bus driver built on the generic bitbang library.

Important symbols/config: `mdio_gpio_info`, GPIO indices `MDC/MDIO/MDO`, line-direction callbacks, and `mdio_gpio_bus_init()`. Supports a separate output pin (`mdo`) and a compatibility quirk for `"microchip,mdio-smi0"` overriding clause 22 opcodes.

Dependencies/integration: Uses gpiod consumer API, `alloc_mdio_bitbang()`, and `of_mdiobus_register()`. Device-tree alias `mdio-gpio` is used to build stable bus IDs.

Risks/study notes: Direction handling changes meaning when `mdo` exists: the shared `mdio` line becomes effectively input-only. The Microchip compatibility mode is easy to miss because it mutates the generic bitbang controller after allocation.

## `sources/bpf-next/drivers/net/mdio/mdio-hisi-femac.c`
Purpose: HiSilicon Fast Ethernet MAC MDIO controller driver for clause 22 transactions.

Important symbols/config: Register pair `MDIO_RWCTRL`/`MDIO_RO_DATA`, completion bit `MDIO_RW_FINISH`, and polling helper `hisi_femac_mdio_wait_ready()`. Probe enables a required clock before registering the bus.

Dependencies/integration: Straightforward MMIO + clock + `of_mdiobus_register()` design, with manual `mdiobus_alloc/free`.

Risks/study notes: No clause 45 support. Clock lifetime spans the full registered bus lifetime rather than per-transaction.

## `sources/bpf-next/drivers/net/mdio/mdio-i2c.c`
Purpose: Library bridge exposing I2C-attached PHYs as an MDIO bus, including generic I2C/SMBus accessors and a RollBall SFP-specific protocol.

Important symbols/config: Default C22/C45 helpers, SMBus fallback helpers, `mdio_i2c_alloc()`, protocol enum handling (`MDIO_I2C_ROLLBALL`, `MDIO_I2C_MARVELL_C22`), and PHY-address mapping `phy_id + 0x40` with reserved 0x10/0x11 exclusion. RollBall support uses page switching, password unlock, command polling, and an alternate address `0x51`.

Dependencies/integration: Meant for consumers like SFP drivers that have an `i2c_adapter` and want a PHYLIB-visible bus. Uses raw I2C transfer APIs and SFP page/password constants from `<linux/sfp.h>`.

Risks: The RollBall path is stateful and slow, with page save/restore and up to ~200 ms poll loops. Generic helpers return `0xffff` on short/no-response cases, matching MDIO-style absent-PHY semantics rather than propagating exact I2C errors. Study notes: separate generic path, SMBus fallback path, and RollBall special case.

## `sources/bpf-next/drivers/net/mdio/mdio-ipq4019.c`
Purpose: Qualcomm IPQ4019/IPQ5018 MDIO controller with clause 22/45 support and programmable MDC divider.

Important symbols/config: `MDIO_MODE/ADDR/DATA/CMD` registers, divider selection helpers, reset hook `ipq_mdio_reset()`, optional resource `eth_ldo_rdy`, and DT `clock-frequency`. AHB clock is assumed 100 MHz if no clock is provided.

Dependencies/integration: Platform MMIO driver with optional clock and optional second memory resource for PHY LDO readiness. Registers with `of_mdiobus_register()` and uses the bus `reset` callback to restore clock/divider state.

Risks: Divider programming only supports powers of two from 8 to 256; unsupported requested rates fail probe. Reset side effects include a 10 ms delay and optional SoC-specific LDO poke, so “reset” is broader than bus cleanup.

## `sources/bpf-next/drivers/net/mdio/mdio-ipq8064.c`
Purpose: Qualcomm IPQ8064 MDIO controller using regmap over an MMIO MAC block.

Important symbols/config: `MII_ADDR_REG_ADDR`, fixed `MII_CLKRANGE_250_300M`, busy polling helper, and special post-write delay for register 31 reads to avoid garbage data. The regmap disables internal locking because MDIO core locking already serializes accesses.

Dependencies/integration: Uses `devm_regmap_init_mmio()` and `of_mdiobus_register()`. Clause 22 only.

Risks/study notes: Hard-coded clock range assumes SoC clock context. The register-31 extra delay is a key quirk; missing it would cause intermittent stale reads.

## `sources/bpf-next/drivers/net/mdio/mdio-moxart.c`
Purpose: MOXA ART MDIO driver with clause 22 access and a simple bus-wide reset routine.

Important symbols/config: Control/data register masks, busy polling via fixed retry count, and `moxart_mdio_reset()` which scans all PHY addresses and sets `BMCR_RESET` where readable.

Dependencies/integration: Standard platform MDIO bus with all IRQ entries preset to `PHY_MAC_INTERRUPT` before `of_mdiobus_register()`.

Risks: Polling is coarse (`mdelay(10)` up to 5 times). Reset behavior is broad and unconditional across readable PHYs; on mixed buses this may be more intrusive than a typical bus reset.

## `sources/bpf-next/drivers/net/mdio/mdio-mscc-miim.c`
Purpose: Microsemi/Microchip MIIM bus controller driver with optional PHY reset register block and programmable bus clock.

Important symbols/config: `mscc_miim_setup()` shared initializer, busy/pending poll helpers, reset routine using `info->phy_reset_offset/bits`, optional `clock-frequency`, and two match-data variants (`ocelot`, `lan966x`). `ignore_read_errors` exists in the core struct but probe passes `false`.

Dependencies/integration: Uses regmap-based resource mapping helpers from Ocelot MFD code, optional reset control, optional clock, and `of_mdiobus_register()`. Also exports `mscc_miim_setup()` for reuse.

Risks: Reset semantics depend on match-data-provided register polarity and bit layout. Poll helper uses a custom macro to fall back to atomic polling when high-res timers are absent. Study notes: distinguish the reusable setup function from the platform probe-specific clock/reset logic.

## `sources/bpf-next/drivers/net/mdio/mdio-mux-bcm-iproc.c`
Purpose: Broadcom iProc MDIO mux controller that exposes multiple child MDIO buses through a hardware selector and a parent `mii_bus`.

Important symbols/config: `start_miim_ops()`, switch callback `mdio_mux_iproc_switch_fn()`, bus numbering split between internal/external ranges (`EXT_BUS_START_ADDR`), and optional core clock rate-adjust programming.

Dependencies/integration: Builds atop generic `mdio_mux_init()` and registers a masked parent bus directly with `mdiobus_register()`. Supports clause 22 and clause 45 on the parent side.

Risks: Hardware base alignment workaround rewrites the resource start/end for backward-compatible DTs. Child numbering semantics are controller-specific and encoded in the switch callback, so DT `reg` values are not simple bus indices.

## `sources/bpf-next/drivers/net/mdio/mdio-mux-bcm6368.c`
Purpose: BCM6368 MDIO mux bus controller exposing internal vs external PHY access through a single bit in the command word.

Important symbols/config: `ext_phy` flag set by `bcm6368_mdiomux_switch_fn()`, raw MMIO read/write helpers, and child `reg` value directly interpreted as mux select.

Dependencies/integration: Uses generic `mdio_mux_init()` after registering a parent bus with `mdiobus_register()`.

Risks/study notes: No clause 45 support. The parent bus `phy_mask = 0x3f` is unusual and worth checking when reasoning about scan behavior.

## `sources/bpf-next/drivers/net/mdio/mdio-mux-gpio.c`
Purpose: GPIO-controlled selector for MDIO bus multiplexing, delegating bus creation to the generic mux framework.

Important symbols/config: `mdio_mux_gpio_switch_fn()` writes the desired child value across a GPIO array with `gpiod_multi_set_value_cansleep()`. State only holds the GPIO descriptors and mux handle.

Dependencies/integration: Pure glue over `mdio_mux_init()`, with no controller-local `mii_bus`. Compatible strings include a legacy Cavium name.

Risks/study notes: Selection value is passed straight through as GPIO bit pattern; DT child `reg` values must match wiring exactly.

## `sources/bpf-next/drivers/net/mdio/mdio-mux-meson-g12a.c`
Purpose: Amlogic G12A MDIO mux that can switch between external MDIO and an internal Ethernet PHY requiring an internal PLL/clock tree.

Important symbols/config: Internal PHY/PLL register blocks, custom CCF registration in `g12a_ephy_glue_clk_register()`, and switch handlers `g12a_enable_internal_mdio()` / `g12a_enable_external_mdio()`. Child IDs are fixed as external `0` and internal `1`.

Dependencies/integration: Uses generic `mdio_mux_init()`, MMIO register programming, and creates internal clocks (`mux`, `pll`) dynamically via clk framework.

Risks: Internal PHY enable sequence is long and timing-sensitive, including PLL lock polling and multiple hard-coded magic register values. This file is both a mux driver and a clock/PHY power-sequencing implementation, so integration surface is wider than other mux drivers.

## `sources/bpf-next/drivers/net/mdio/mdio-mux-meson-gxl.c`
Purpose: Amlogic GXL MDIO mux switching between external MDIO and an integrated PHY.

Important symbols/config: Register definitions in `ETH_REG2/3/4`, internal PHY power-up sequence in `gxl_enable_internal_mdio()`, and fixed child IDs 0/1. It programs a hard-coded internal PHY ID `EPHY_GXL_ID`.

Dependencies/integration: Generic mux framework plus a required enabled reference clock `ref`.

Risks/study notes: The internal PHY ID must align with the matching PHY driver expectations; that coupling is mentioned in code comments. Much simpler than the G12A version because no dynamic PLL registration is involved.

## `sources/bpf-next/drivers/net/mdio/mdio-mux-mmioreg.c`
Purpose: Generic MDIO mux driver for a memory-mapped selector register of width 8/16/32 bits.

Important symbols/config: `mdio_mux_mmioreg_switch_fn()` ioremaps the selector register on each switch, applies `mux-mask`, and writes the desired child value if changed. Probe validates resource size and child `reg` values against the mask.

Dependencies/integration: Pure generic mux glue over OF resources and `mdio_mux_init()`.

Risks: Repeated `ioremap/iounmap` on each switch is simple but potentially slow. Selector semantics depend entirely on DT `mux-mask` and child `reg` properties, so configuration correctness matters more than driver logic.

## `sources/bpf-next/drivers/net/mdio/mdio-mux-multiplexer.c`
Purpose: MDIO mux implementation backed by the generic kernel multiplexer subsystem (`mux_control`).

Important symbols/config: `mdio_mux_multiplexer_switch_fn()` optionally deselects the current channel before selecting the desired one, tracked by `do_deselect`.

Dependencies/integration: Uses `devm_mux_control_get()` and then delegates MDIO child bus creation to `mdio_mux_init()`.

Risks/study notes: Deselect/select ordering is explicit and errors on deselect abort the switch. Removal also deselects if needed, so the mux API state is preserved across shutdown.

## `sources/bpf-next/drivers/net/mdio/mdio-mux.c`
Purpose: Core MDIO mux framework that creates child `mii_bus` instances and serializes parent-bus access through a switch callback.

Important symbols/config: `mdio_mux_parent_bus`, `mdio_mux_child_bus`, read/write trampolines for clause 22 and clause 45, `mdio_mux_init()`, and `mdio_mux_uninit()`. Parent bus locking is done via `parent_bus->mdio_lock` with nested lock class `MDIO_MUTEX_MUX`.

Dependencies/integration: Consumed by all `mdio-mux-*` frontends. It can either find a parent bus via `mdio-parent-bus` phandle or use a provided parent `mii_bus`.

Risks: Child bus list cleanup unregisters/frees all children but does not individually deallocate wrapper structs beyond devm lifetime. Probe-defer handling is selective: a deferred child registration aborts the whole mux. Study notes: this file defines the actual bus-switch serialization contract.

## `sources/bpf-next/drivers/net/mdio/mdio-mvusb.c`
Purpose: USB-to-MDIO adapter driver for a Marvell development-board accessory.

Important symbols/config: USB VID/product match table, command buffer layout (`MVUSB_CMD_*`), and simple bulk-message-based `read`/`write` routines using reverse-engineered preamble words.

Dependencies/integration: Registers a standard `mii_bus` via `of_mdiobus_register()` from a USB interface context.

Risks/study notes: Protocol is minimally documented in comments (“Reversed from USB PCAPs”), so behavior is effectively hardware-specific reverse engineering. No clause 45 support.

## `sources/bpf-next/drivers/net/mdio/mdio-octeon.c`
Purpose: Platform wrapper that instantiates a Cavium MDIO bus on Octeon hardware using the shared `mdio-cavium` backend.

Important symbols/config: Enables the controller by setting `SMI_EN`, wires in shared clause 22/45 ops, and disables the controller again on failure/remove.

Dependencies/integration: Thin layer over `cavium_mdiobus_*` helpers plus `of_mdiobus_register()`.

Risks/study notes: Most interesting logic is in `mdio-cavium.c`; this file is mainly lifecycle and resource hookup.

## `sources/bpf-next/drivers/net/mdio/mdio-pic64hpsc.c`
Purpose: Microchip PIC64-HPSC/HX MDIO controller driver with clause 22 support and programmable prescaler.

Important symbols/config: `MDIO_TRIGGER_BIT`, read-status `MDIO_READOK_BIT`, prescaler register, and TA/error handling in `pic64hpsc_mdio_c22_read()`. DT `clock-frequency` defaults to 2.5 MHz.

Dependencies/integration: Uses enabled clock rate to compute `div = ceil(rate / (2*bus_freq)) - 1`, then registers via `devm_of_mdiobus_register()`.

Risks: `MDIO_READOK_BIT` interpretation is inverted hardware-specific TA semantics, and the driver suppresses that check when `phy_ignore_ta_mask` says so. Clause 22 only.

## `sources/bpf-next/drivers/net/mdio/mdio-realtek-rtl9300.c`
Purpose: MDIO controller abstraction for RTL9300 switches where software talks to PHYs indirectly through switch ports and SMI bus mappings.

Important symbols/config: Port-to-(bus,addr) mapping arrays, `rtl9300_mdio_phy_to_port()`, clause 22/45 accessors via `SMI_ACCESS_PHY_CTRL_*`, and `rtl9300_mdiobus_init()` which programs polling/interface-selection tables. Bus personality (C22 vs C45) is inferred from child PHY compatibles.

Dependencies/integration: Requires sibling `ethernet-ports` parsing and `phy-handle` traversal to build switch-port mappings. Uses parent syscon regmap and registers one logical `mii_bus` per child MDIO controller node.

Risks: This is configuration-heavy; correctness depends on DT topology and consistent `phy-handle` relationships. Mixed C22/C45 on one SMI bus is explicitly unsupported because mode is selected bus-wide. Study notes: understand port mapping first, then bus creation, then hardware initialization.

## `sources/bpf-next/drivers/net/mdio/mdio-regmap.c`
Purpose: Helper to expose a regmap-backed MDIO-like device as a one-address clause 22 `mii_bus`.

Important symbols/config: `devm_mdio_regmap_register()`, `mdio_regmap_priv`, and `valid_addr` gate. Optional `autoscan` controls whether only `valid_addr` is probed or all scanning is disabled.

Dependencies/integration: Library-style component for integrated PHY/PCS blocks already accessible through regmap rather than a real MDIO controller.

Risks/study notes: Only clause 22 and only one PHY address are supported. This is useful infrastructure, not a standalone platform driver.

## `sources/bpf-next/drivers/net/mdio/mdio-sun4i.c`
Purpose: Allwinner sun4i EMAC MDIO interface driver using a simple command/data MMIO block and optional PHY regulator.

Important symbols/config: `EMAC_MAC_M*` register set, 100 ms timeout loop around `EMAC_MAC_MIND_REG`, and optional regulator `"phy"` enabled for the bus lifetime.

Dependencies/integration: Standard `mdiobus_alloc_size()` + `of_mdiobus_register()` platform driver with manual cleanup.

Risks: Busy-wait uses `msleep(1)` until timeout, so failures are slow. No clause 45 support. Regulator handling is optional but directly affects probe success when present.
