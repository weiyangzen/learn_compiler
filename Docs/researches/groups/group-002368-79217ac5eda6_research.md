## `sources/bpf-next/drivers/net/dsa/microchip/ksz_common.c`
Core DSA switch implementation for Microchip KSZ/LAN families. This file binds chip-specific ops/tables into a common runtime, handles switch detection/registration, phylink/EEE/MDIO/IRQ/PTP/DCB/WoL integration, MIB collection, STP membership updates, traffic control setup, and global chip metadata export via `ksz_switch_chips`.

Important symbols/configuration:
- `ksz_switch_chips[]`: central per-chip capability table. Encodes IDs, port counts, CPU port masks, MIB layout, XMII control encoding, regmap access tables, PTP/EEE/SGMII/MDIO support, and chip-specific `ksz_dev_ops`.
- `ksz_*_dev_ops` and `*_phylink_mac_ops`: vtable layer selecting family-specific implementations from `ksz8.h`, `ksz9477.h`, `lan937x.h`.
- Register/mask/shift arrays like `ksz8463_regs`, `ksz9477_masks`, `lan937x_shifts`: abstract family register layout differences behind indexed enums from `ksz_common.h`.
- `ksz_setup` / `ksz_teardown` / `ksz_switch_register` / `ksz_switch_remove`: probe and lifecycle path.
- `ksz_update_port_member`: recomputes hardware forwarding membership from bridge membership, STP state, isolation, HSR, and CPU-port reachability.
- `ksz_mdio_register`, `ksz_parse_dt_phy_config`, `ksz_irq_phy_setup`: build the user MDIO bus, optionally through a parent side-MDIO bus.
- `ksz_r_mib_stats64`, `ksz88xx_r_mib_stats64`, `ksz_mib_read_work`: convert raw counters into kernel link stats and schedule periodic refresh.
- `ksz_support_eee`, `ksz_set_mac_eee`: expose only hardware that is considered operational, with explicit errata exclusions.
- `ksz_switch_macaddr_get/put`, `ksz_hsr_join/leave`, `ksz_get_wol`/`ksz_set_wol`: shared switch-MAC ownership for WoL and HSR offload.

Dependencies/integration:
- Heavy dependence on DSA, phylink, ethtool, switchdev, bridge/VLAN/HSR, IRQ domain, OF/MDIO, regmap, and PTP/DCB helper files in this driver subtree.
- Calls into chip-family helpers declared in `ksz8.h`, `ksz9477.h`, `lan937x.h`, plus `ksz_dcb.h` and `ksz_ptp.h`.
- Exported APIs `ksz_switch_chips`, `ksz_switch_alloc`, `ksz_switch_register`, `ksz_switch_shutdown`, etc. are the glue used by bus frontends like SPI/I2C.

Risks:
- Capability is table-driven; a bad `ksz_chip_data` entry can mis-map registers, MIBs, IRQ counts, or interface modes across an entire variant.
- Several behaviors are shared across many chips despite hardware quirks; comments explicitly note non-contiguous port maps, errata, and inferred EEE/LPI behavior.
- Locking is split across mutexes, spinlocks, delayed work, IRQ threads, and RTNL-sensitive MAC ownership; correctness depends on call-context discipline.

Study notes:
- Read this file as the control-plane hub: first `ksz_switch_chips[]`, then lifecycle (`ksz_switch_register`/`ksz_setup`), then subsystems (MDIO, IRQ, stats, phylink, TC, WoL).
- The indexed `regs`/`masks`/`shifts` arrays are the key abstraction that lets common code span multiple switch families.

## `sources/bpf-next/drivers/net/dsa/microchip/ksz_common.h`
Shared internal header defining the driver’s core data model, register abstractions, helper macros, inline regmap accessors, and the `ksz_dev_ops` interface consumed by `ksz_common.c` and bus/chip backends.

Important symbols/configuration:
- `struct ksz_chip_data`: per-variant static metadata, including capabilities, port properties, register tables, and regmap access filters.
- `struct ksz_device`: main runtime object holding DSA switch, regmaps, locks, IRQ/PTP state, port array, PHY mapping, WoL/HSR state, and bus-private data.
- `struct ksz_port`, `struct ksz_port_mib`, `struct ksz_irq`, `struct ksz_switch_macaddr`: per-port stats/IRQ/PTP/MAC-sharing state.
- `struct ksz_dev_ops`: family backend contract for PHY/MIB/VLAN/FDB/MDB/mirror/MTU/PME/PTP/PCS/setup/reset/init hooks.
- Enums `ksz_model`, `ksz_regs`, `ksz_masks`, `ksz_shifts`, `ksz_xmii_ctrl0/1`: index spaces for the table-driven register abstraction.
- Inline accessors `ksz_read8/16/32`, `ksz_write*`, `ksz_pread*`, `ksz_pwrite*`, `ksz_prmw*`, and chip-family predicates like `is_ksz8`, `is_lan937x`, `ksz_is_sgmii_port`.
- Regmap config macros `KSZ_REGMAP_TABLE` and `KSZ8463_REGMAP_TABLE` used by the SPI frontend.

Dependencies/integration:
- Pulls in kernel regmap, DSA, PHY, PCS/XPCS, IRQ, platform-data, and PTP definitions.
- Serves as the common ABI between bus layer (`ksz_spi.c`), common control plane (`ksz_common.c`), and chip-family implementation files not shown here.

Risks:
- This header is effectively the internal ABI of the driver; changes to structure layout or `ksz_dev_ops` must stay synchronized with every backend.
- Table-indexed register indirection is compact but brittle: wrong enum/table alignment silently redirects register access.
- Some helpers log on every regmap failure; repeated bus faults can be noisy.

Study notes:
- `struct ksz_chip_data` and `struct ksz_dev_ops` are the two most important types.
- The regmap macro layer explains how the same common code talks to very different SPI framing/register-width schemes.

## `sources/bpf-next/drivers/net/dsa/microchip/ksz_dcb.c`
Implements DCB-related priority handling: default per-port priority, global DSCP-to-priority mapping, and per-port apptrust source selection for KSZ8 and KSZ9477-class devices.

Important symbols/configuration:
- Register selectors split by family: `KSZ8_REG_PORT_1_CTRL_0`, `KSZ9477_REG_PORT_MRI_PRIO_CTRL`, `KSZ9477_REG_DIFFSERV_PRIO_MAP`, etc.
- `ksz_supported_apptrust[]` and `ksz_supported_apptrust_variants[]`: supported selectors and their fixed hardware priority ordering.
- Helper selectors `ksz_get_default_port_prio_reg`, `ksz_get_dscp_prio_reg`, `ksz_get_apptrust_map_and_reg`: normalize family-specific register layout.
- Public entry points: `ksz_port_get/set_default_prio`, `ksz_port_get/add/del_dscp_prio`, `ksz_port_get/set_apptrust`, `ksz_dcb_init_port`, `ksz_dcb_init`.

Dependencies/integration:
- Uses `ksz_common.h` accessors and chip-family predicates.
- Relies on `net/dscp.h` and `net/ieee8021q.h` helpers to translate DSCP to IEEE traffic type and traffic class.
- Called from `ksz_common.c` during switch setup and per-port setup, and exposed through DSA ops.

Risks:
- DSCP mapping is global, not per-port, so per-port API surface is backed by shared hardware state.
- Apptrust ordering is fixed by hardware; unsupported selector sets are rejected rather than emulated.
- KSZ8 families compress priorities differently from KSZ9477-class devices, so translation logic is easy to misuse if extended.

Study notes:
- The file’s main design point is “same user-facing DCB hooks, different register encodings.”
- For KSZ9xxx, note the explicit enabling of DSCP remapping to make behavior predictable instead of relying on raw DSCP bits.

## `sources/bpf-next/drivers/net/dsa/microchip/ksz_dcb.h`
Small public internal header for DCB helpers used by the common switch code.

Important symbols/configuration:
- Declares DCB operations for default priority, DSCP priority, apptrust, and init paths.
- Includes `ksz_common.h`, so it is coupled to the common device model.

Dependencies/integration:
- Consumed by `ksz_common.c` to wire DCB support into `dsa_switch_ops` and probe/setup flows.
- Backed entirely by `ksz_dcb.c`.

Risks:
- Prototype surface is straightforward; main risk is signature drift versus `ksz_dcb.c` or DSA callback expectations.

Study notes:
- This header is only an interface shim; the actual policy and register handling live in `ksz_dcb.c`.

## `sources/bpf-next/drivers/net/dsa/microchip/ksz_ptp.c`
Implements hardware timestamping and PTP clock support for capable KSZ/LAN parts, including PHC registration, timestamp reconstruction, per-port TX/RX timestamp enablement, nested PTP IRQ handling, and periodic output via the trigger unit.

Important symbols/configuration:
- Clock constants: `KSZ_PTP_INC_NS`, `KSZ_MAX_DRIFT_CORR`, `KSZ_MAX_PULSE_WIDTH`, `KSZ_PTP_INT_START`.
- PHC operations: `ksz_ptp_gettime`, `ksz_ptp_settime`, `ksz_ptp_adjfine`, `ksz_ptp_adjtime`, `ksz_ptp_enable`, `ksz_ptp_do_aux_work`, `ksz_ptp_verify_pin`.
- Timestamp data path: `ksz_port_txtstamp`, `ksz_port_rxtstamp`, `ksz_port_deferred_xmit`, `ksz_tstamp_reconstruct`, `ksz_ptp_txtstamp_skb`.
- Trigger/perout path: `ksz_ptp_enable_perout`, `ksz_ptp_configure_perout`, `ksz_ptp_tou_reset/start`, `ksz_ptp_restart_perout`.
- IRQ path: `ksz_ptp_irq_setup/free`, `ksz_ptp_irq_thread_fn`, `ksz_ptp_msg_thread_fn`, custom PTP IRQ chip/domain helpers.
- `ksz_ptp_clock_register` sets P2P transparent-clock related bits and registers the PHC.

Dependencies/integration:
- Uses the common device model, port state, and reg accessors from `ksz_common.h`.
- Depends on `ksz_ptp_reg.h` bit definitions and the shared skb control block helpers/types from code not shown.
- Integrated by `ksz_common.c` during setup/teardown and exposed via DSA timestamping hooks.

Risks:
- Timestamp reconstruction uses partial hardware timestamps plus a periodically refreshed software shadow of clock time; correctness depends on bounded skew and prompt auxiliary work.
- TX timestamp delivery relies on deferred transmit plus IRQ/completion timing; missed IRQs or long latency can drop timestamps.
- Perout mode is single-mode stateful hardware (`tou_mode`), so concurrent feature use is intentionally limited.

Study notes:
- Separate three concerns when reading: PHC control, packet timestamping, and trigger/perout.
- The code assumes only P2P mode is presently supported and configures message handling accordingly.

## `sources/bpf-next/drivers/net/dsa/microchip/ksz_ptp.h`
Internal PTP interface header with feature-gated declarations and fallback stubs when `CONFIG_NET_DSA_MICROCHIP_KSZ_PTP` is disabled.

Important symbols/configuration:
- `struct ksz_ptp_data`: PHC capability object, clock handle, pin config, locking, shadow clock time, and perout state.
- `enum ksz_ptp_tou_mode`: trigger-unit mode tracking.
- Function declarations for PHC registration, timestamping hooks, deferred TX worker, and PTP IRQ setup/free.
- In the disabled-config branch, most hooks become `NULL` macros or inline no-ops.

Dependencies/integration:
- Included by `ksz_common.h` and used transitively across the driver.
- The conditional API shape lets `ksz_switch_ops` wire PTP hooks even when the feature is compiled out.

Risks:
- The `NULL` macro substitution pattern means callers must tolerate absent callbacks exactly as done in `ksz_common.c`.
- Any mismatch between enabled/disabled struct expectations would be compile-time sensitive.

Study notes:
- This header is mainly about build-time feature shaping rather than runtime logic.

## `sources/bpf-next/drivers/net/dsa/microchip/ksz_ptp_reg.h`
Register and bitfield definitions for the KSZ PTP/trigger block and per-port PTP timestamp interrupt registers.

Important symbols/configuration:
- Global PTP clock control/status registers: `REG_PTP_CLK_CTRL`, `REG_PTP_CTRL_STAT__4`, `REG_PTP_MSG_CONF1`, `REG_PTP_SUBNANOSEC_RATE`.
- Trigger-unit programming registers: `REG_TRIG_TARGET_*`, `REG_TRIG_CTRL__4`, `REG_TRIG_CYCLE_WIDTH`, `REG_TRIG_PULSE_WIDTH__4`.
- Pin/LED routing definitions for LAN937x GPIO-perout use.
- Per-port timestamp registers and interrupt bits: `REG_PTP_PORT_SYNC_TS`, `REG_PTP_PORT_XDELAY_TS`, `REG_PTP_PORT_PDRESP_TS`, `REG_PTP_PORT_TX_INT_STATUS__2`, message index constants.

Dependencies/integration:
- Consumed directly by `ksz_ptp.c`.
- Represents ABI-relevant hardware programming constants; wrong values would corrupt PHC/timestamp/perout behavior.

Risks:
- This header encodes hardware contract directly; any typo changes device programming semantics.
- Mixed register widths and suffix conventions (`__2`, `__4`) matter for correct accessor choice.

Study notes:
- Best read alongside `ksz_ptp.c`; this file provides the numeric map, while `ksz_ptp.c` provides sequencing and policy.

## `sources/bpf-next/drivers/net/dsa/microchip/ksz_spi.c`
SPI transport frontend for the common KSZ driver. It builds regmaps for each access width/chip framing, probes matched devices, initializes the common switch object, and registers the Linux SPI driver.

Important symbols/configuration:
- SPI framing constants for each family: `KSZ8463_SPI_ADDR_SHIFT`, `KSZ8795_SPI_ADDR_SHIFT`, `KSZ8863_SPI_ADDR_SHIFT`, `KSZ9477_SPI_ADDR_SHIFT`.
- Regmap config tables generated by `KSZ_REGMAP_TABLE` / `KSZ8463_REGMAP_TABLE`.
- `ksz8463_reg`, `ksz8463_spi_read`, `ksz8463_spi_write`: custom transaction formatting for KSZ8463, including endian handling.
- `ksz_spi_probe`: selects the correct regmap config from matched chip data, initializes all width-specific regmaps, sets SPI mode 3, stores IRQ, and calls `ksz_switch_register`.
- `ksz_dt_ids` and `ksz_spi_ids`: supported compatible strings and SPI IDs mapped to `ksz_switch_chips[]`.
- `ksz_spi_remove`, `ksz_spi_shutdown`, `ksz_spi_pm_ops`: lifecycle hooks.

Dependencies/integration:
- Consumes `ksz_common.h` and the exported `ksz_switch_chips`/allocation/register helpers from `ksz_common.c`.
- Uses regmap SPI backend and the kernel SPI driver model.
- This is the bus-facing entry point that instantiates the common DSA driver.

Risks:
- Picking the wrong regmap config for a chip would break every register access.
- `ksz8463` is special-cased heavily; its framing and endianness differ from the other families.
- Probe saves DT match chip ID before detection; later `ksz_check_device_id` relies on the common layer to catch mismatches.

Study notes:
- The main thing to understand here is that transport differences are pushed into regmap config, keeping the rest of the driver mostly bus-agnostic.
- `ksz_spi_probe` is the handoff boundary from SPI enumeration into the generic switch core.

## `sources/bpf-next/drivers/net/dsa/microchip/lan937x.h`
Header declaring LAN937x-specific backend operations used by the common KSZ framework.

Important symbols/configuration:
- Declares hooks for reset/setup/teardown, CPU-port config, MDIO preinit and PHY address-map creation, PHY access, MTU change, phylink caps, RGMII delay setup, ageing time, and CBS credit increment programming.

Dependencies/integration:
- Referenced by `ksz_common.c` when building `lan937x_dev_ops`.
- Implies that LAN937x variants plug into the same `ksz_dev_ops` model as KSZ families, with custom MDIO and queueing behavior.

Risks:
- This file is declaration-only; correctness depends on the unseen LAN937x implementation matching these hooks and the expectations encoded in `lan937x_dev_ops`.

Study notes:
- Useful as a quick inventory of which common behaviors LAN937x overrides relative to generic KSZ9477-style handling.
