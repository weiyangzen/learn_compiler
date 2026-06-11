## `sources/bpf-next/drivers/net/bonding/bond_options.c`
- Purpose: central option registry and setter layer for the bonding driver. It maps user-visible option names to metadata (`struct bond_option`), parses values, enforces mode/lifecycle constraints, and mutates `bond->params` or related runtime state.
- Important symbols: the `bond_opts[BOND_OPT_LAST]` table is the core manifest; per-option value tables (`bond_mode_tbl`, `bond_xmit_hashtype_tbl`, etc.) define enums/ranges/defaults; `bond_opt_parse()`, `bond_opt_check_deps()`, `__bond_opt_set()`, and `__bond_opt_set_notify()` implement the generic control path.
- Dependencies: tightly coupled to `struct bonding`, `struct bond_params`, slave iteration macros, RTNL locking, workqueues (`mii_work`, `arp_work`), netdevice notifiers, XDP checks, IPv4 ARP target helpers, and optional IPv6 neighbor-solicitation handling behind `CONFIG_IPV6`.
- Integration role: this is the backend for sysfs/netlink-style option changes. `bond_sysfs.c` resolves attribute names to these options, and procfs/readout code reflects many of the same `bond->params` fields.
- Risks: many setters have side effects beyond simple assignment, e.g. mode changes disable incompatible monitoring, delay values are stored as `miimon` multiples, ARP and MII monitoring are mutually exclusive, and some setters depend on device state (`IFF_UP`) or absence of slaves. Raw-value options (`BOND_OPTFLAG_RAWVAL`) bypass normal parsing and rely on ad hoc string formats like `+ifname`, `-ifname`, `ifname:qid`, `+ip`, `-ip`.
- Study notes: read this file as two layers: declarative option metadata first, imperative per-option setter logic second. The dependency flags (`NOSLAVES`, `IFDOWN`, `unsuppmodes`) are the quickest way to understand when each knob is legal.

## `sources/bpf-next/drivers/net/bonding/bond_procfs.c`
- Purpose: implements `/proc/net/bonding/<bond>` seq_file output for human-readable bond status and slave status.
- Important symbols: `bond_info_seq_ops` drives iteration over slaves under RCU; `bond_info_show_master()` prints bond-wide configuration/state; `bond_info_show_slave()` prints per-slave link, queue, and 802.3ad details.
- Dependencies: procfs/seq_file APIs, `pde_data()` to recover `struct bonding *`, RCU-protected slave traversal, bonding option lookup helpers (`bond_opt_get_val()`), and 802.3ad helpers such as `__bond_3ad_get_active_agg_info()`.
- Integration role: read-only observability surface for admins and scripts. It mirrors fields configured by `bond_options.c` and exposed by sysfs, with extra privileged 802.3ad detail gated by `capable(CAP_NET_ADMIN)`.
- Risks: output is mode-sensitive and capability-sensitive, so parsers must tolerate missing sections/fields. Many displayed delays are derived values (`stored_multiplier * miimon`), not raw stored counters.
- Study notes: this file is useful as a summary of which `bond->params` fields matter operationally; it also shows which internal values are considered stable enough to expose.

## `sources/bpf-next/drivers/net/bonding/bond_sysfs.c`
- Purpose: defines the bond master sysfs control plane, both the global `bonding_masters` file and per-bond `bonding/*` attributes.
- Important symbols: `bonding_store_bonds()` creates/deletes whole bond devices via `+ifname` / `-ifname`; `bonding_sysfs_store_option()` maps attribute names to `bond_option` entries; dozens of `bonding_show_*()` functions expose current values; `bonding_group` aggregates per-bond attributes.
- Dependencies: sysfs/class attribute APIs, net namespace helpers (`bond_net`), RTNL, `bond_opt_get_by_name()`, `bond_opt_tryset_rtnl()`, and bonding device/slave state under RCU.
- Integration role: user-facing configuration frontend layered directly on `bond_options.c`. Attribute names intentionally match option names from the option table so writes can be dispatched generically.
- Risks: show paths often print derived or filtered state rather than raw storage; several attributes exist mainly for compatibility (`use_carrier`, dual aliases `num_grat_arp` / `num_unsol_na`). Writes clone the input buffer and pass it to option-specific parsers, so each option’s string grammar still matters.
- Study notes: this file is mostly glue. The fastest way to understand a sysfs attribute is to locate its `DEVICE_ATTR(...)` here, then jump to the corresponding option setter in `bond_options.c`.

## `sources/bpf-next/drivers/net/bonding/bond_sysfs_slave.c`
- Purpose: exports read-only per-slave sysfs files on slave kobjects.
- Important symbols: custom `struct slave_attribute`, `slave_show()`, and the `slave_attrs[]` list; concrete show methods cover state, MII status, link failure count, permanent MAC, queue ID, and limited 802.3ad state.
- Dependencies: bonding slave state helpers, `to_slave(kobj)`, RCU for aggregator access, and generic sysfs file creation/removal.
- Integration role: complements the per-bond sysfs group with per-slave inspection points; used after a device is enslaved and its slave kobject exists.
- Risks: most 802.3ad fields degrade to `"N/A"` outside 802.3ad mode or without an attached aggregator, so consumers cannot assume numeric output.
- Study notes: very small file; the main design detail is that slaves use their own lightweight attribute type and `sysfs_ops`, not ordinary `device_attribute`.

## `sources/bpf-next/drivers/net/can/Kconfig`
- Purpose: top-level Kconfig menu for CAN network device drivers and common CAN netlink support.
- Important symbols/configuration: `CAN_DEV` gates the subtree; `CAN_NETLINK` enables the shared CAN device framework; `CAN_CALC_BITTIMING` toggles bitrate-to-timing calculation; individual drivers (`CAN_AT91`, `CAN_BXCAN`, `CAN_CAN327`, etc.) add hardware/virtual implementations.
- Dependencies: many entries depend on bus/platform capabilities (`HAS_IOMEM`, `PCI`, `TTY`, `OF`, `COMPILE_TEST`) and some select shared facilities like `CAN_RX_OFFLOAD` or `NET_DEVLINK`.
- Integration role: determines which driver objects are reachable from the build and whether shared framework features are compiled into `can-dev`.
- Risks: `CAN_NETLINK` is effectively required for most real hardware drivers; disabling `CAN_CALC_BITTIMING` pushes more responsibility to userspace to supply raw timing fields.
- Study notes: the `source` includes show the CAN subtree structure. This file is the quickest overview of which drivers live under `drivers/net/can/`.

## `sources/bpf-next/drivers/net/can/Makefile`
- Purpose: build manifest for the CAN driver subtree.
- Important symbols/configuration: `obj-$(CONFIG_...)` lines map Kconfig symbols to objects/subdirectories; unconditional `obj-y += dev/ esd/ rcar/ ...` pulls shared or nested directories into the tree; `subdir-ccflags-$(CONFIG_CAN_DEBUG_DEVICES) += -DDEBUG` enables debug logging globally for this subtree.
- Dependencies: directly coupled to Kconfig symbol names from `drivers/net/can/Kconfig` and child directories’ own Makefiles.
- Integration role: turns configuration choices into linked objects/modules, including nested driver families like `c_can/`, `m_can/`, `usb/`, and `spi/`.
- Risks: unconditional `obj-y` entries mean some directory traversal happens regardless of per-driver module selection; actual object inclusion still depends on child Makefiles and configs.
- Study notes: useful for mapping a config symbol to a source path quickly, especially for multi-object drivers like `c_can`.

## `sources/bpf-next/drivers/net/can/at91_can.c`
- Purpose: full CAN netdevice driver for Atmel AT91 on-chip controllers, with mailbox-based RX/TX and CAN RX offload integration.
- Important symbols: `struct at91_priv`, `enum at91_reg`, mailbox helpers (`AT91_MMR/MID/MSR/...`), device-type tables for SAM9263 vs SAM9X5, `at91_setup_mailboxes()`, `at91_start_xmit()`, `at91_mailbox_read()`, IRQ handlers, and probe/remove logic.
- Dependencies: Linux CAN core (`alloc_candev`, `open_candev`, error skb helpers), `can_rx_offload`, platform resources, clock API, optional PHY transceiver, OF match data, and sysfs only for the SAM9263-specific `mb0_id` knob.
- Integration role: exposes one CAN netdevice backed by a mailbox/FIFO hardware model. RX goes through timestamped rx-offload; TX uses echo skbs and mailbox priorities; line/frame errors are translated into standard CAN error frames.
- Risks: hardware errata shape behavior, especially mailbox 0 handling and bus-off recovery comments. The TX ring logic uses encoded mailbox/priority counters and intentionally stops the queue on wraparound. Probe uses older manual `request_mem_region`/`ioremap` patterns instead of devm for some resources.
- Study notes: read in this order: register definitions, device-type geometry helpers, mailbox/TX algorithm, IRQ/error handling, then probe/open/close. The comments around TX priority and mailbox usage are essential.

## `sources/bpf-next/drivers/net/can/bxcan.c`
- Purpose: CAN netdevice driver for STM32 bxCAN controllers, including dual-controller/shared-filter setups and FIFO-based RX offload.
- Important symbols: `struct bxcan_priv`, `struct bxcan_regs`, filter-control register definitions, controller config enum (`BXCAN_CFG_SINGLE`, `..._DUAL_PRIMARY`, `..._DUAL_SECONDARY`), `bxcan_enable_filters()`, `bxcan_chip_start()`, RX/TX/state-change ISRs, and PM suspend/resume handlers.
- Dependencies: Linux CAN core, `can_rx_offload`, platform/OF probing, clock API, `syscon`/`regmap` for shared global filter memory, and `readx_poll_timeout()` for mode transitions.
- Integration role: wraps the bxCAN controller as a CAN netdevice with separate RX/TX/SCE IRQs. Shared filter registers are configured to accept all traffic into FIFO0 for the selected primary/secondary instance.
- Risks: shared filter memory makes multi-instance behavior configuration-sensitive. TX bookkeeping is a simple 3-mailbox head/tail scheme, so queue-stop/wake correctness depends on barriers. Error handling uses controller state plus offload timestamps captured from RX paths.
- Study notes: the filter-management functions are central for understanding multi-controller deployments; the driver otherwise follows a conventional CAN pattern with rx-offload and dedicated IRQ paths.

## `sources/bpf-next/drivers/net/can/c_can/Kconfig`
- Purpose: Kconfig menu for Bosch C_CAN/D_CAN support and its bus-specific frontends.
- Important symbols/configuration: `CAN_C_CAN` enables the shared core; `CAN_C_CAN_PLATFORM` and `CAN_C_CAN_PCI` select platform-bus and PCI wrappers respectively.
- Dependencies: base menu depends on `HAS_IOMEM`; PCI frontend additionally depends on `PCI`.
- Integration role: controls whether the shared multi-object driver (`c_can.o`) and bus adapters are built.
- Risks: enabling only the core without a transport frontend is not useful by itself in this subtree.
- Study notes: extremely small; the real implementation split is core logic in `c_can_main.c` plus per-bus register-access/probe code.

## `sources/bpf-next/drivers/net/can/c_can/Makefile`
- Purpose: build manifest for the Bosch C_CAN driver family.
- Important symbols/configuration: `c_can-objs += c_can_ethtool.o c_can_main.o` defines the shared core object; platform and PCI wrappers are separate objects behind `CONFIG_CAN_C_CAN_PLATFORM` and `CONFIG_CAN_C_CAN_PCI`.
- Dependencies: mirrors the Kconfig split between shared logic and bus-specific shims.
- Integration role: shows that `c_can.o` is a multi-object composite, not a single source file.
- Risks: none in logic, but this file matters when tracing symbol origins during linking.
- Study notes: use this to understand why exported helpers from `c_can_main.c` are consumed by both platform and PCI drivers.

## `sources/bpf-next/drivers/net/can/c_can/c_can.h`
- Purpose: shared register map, hardware abstractions, and private driver structures for C_CAN/D_CAN implementations.
- Important symbols: register enums and two register maps (`reg_map_c_can`, `reg_map_d_can`), `struct c_can_driver_data`, `struct c_can_raminit`, `struct c_can_tx_ring`, `struct c_can_priv`, exported lifecycle helpers (`alloc_c_can_dev()`, `register_c_can_dev()`, etc.), and inline TX ring helpers.
- Dependencies: Linux CAN core types, `regmap` for optional syscon RAMINIT, and bus wrappers that fill in function pointers for register access.
- Integration role: common contract between the shared core (`c_can_main.c`) and the platform/PCI frontends. The core relies heavily on the function pointers and geometry fields defined here.
- Risks: TX free-space semantics differ between `BOSCH_D_CAN` and `BOSCH_C_CAN`; the inline helper documents that D_CAN behaves more like a FIFO while C_CAN transmission is priority-ordered by object number.
- Study notes: this header is the architectural map of the driver family. Understanding `struct c_can_priv` is prerequisite to reading the rest.

## `sources/bpf-next/drivers/net/can/c_can/c_can_ethtool.c`
- Purpose: minimal ethtool support for C_CAN, mainly ring parameter reporting.
- Important symbols: `c_can_get_ringparam()` populates max/pending RX/TX object counts from `struct c_can_priv`; `c_can_ethtool_ops` also exposes generic timestamp info via `ethtool_op_get_ts_info`.
- Dependencies: netdevice private state from `c_can.h`, CAN core setup done elsewhere.
- Integration role: small user-space introspection layer attached by `register_c_can_dev()`.
- Risks: it reports message-object counts, not descriptor rings in the NIC sense; tooling must interpret those values as hardware mailbox/object capacity.
- Study notes: tiny file, but it confirms how RX/TX object partitioning is surfaced externally.

## `sources/bpf-next/drivers/net/can/c_can/c_can_main.c`
- Purpose: shared runtime implementation for Bosch C_CAN/D_CAN controllers: message-object management, TX/RX, NAPI polling, state/error handling, bittiming, open/close, and exported core helpers.
- Important symbols: register/control bit definitions, interface macros (`C_CAN_IFACE`), message-object helpers (`c_can_obj_update()`, `c_can_setup_tx_object()`, `c_can_setup_receive_object()`), TX path (`c_can_start_xmit()`), RX/NAPI path (`c_can_do_rx_poll()` / `c_can_poll()`), error handlers, and exported device helpers (`alloc_c_can_dev()`, `register_c_can_dev()`, PM helpers).
- Dependencies: CAN core, NAPI, bus-specific register access callbacks from `c_can_priv`, optional runtime PM and pinctrl, and RAMINIT hooks supplied by platform/PCI glue.
- Integration role: this is the family core. Platform and PCI files only provide resource setup and register access; all protocol-facing behavior lives here.
- Risks: behavior differs materially between C_CAN and D_CAN in several paths: register layout, TX queue semantics, software reset, NEWDAT clearing, cached transmit behavior, and power-management support. The code also relies on two interface registers (`IF_NAPI`, `IF_TX`) to avoid contention between RX polling and TX.
- Study notes: the message-object model is the key concept. RX uses the first half of objects as a pseudo-FIFO, TX uses the second half. Read the long comments around configuration, TX busy handling, and pending-bit adjustment carefully.

## `sources/bpf-next/drivers/net/can/c_can/c_can_pci.c`
- Purpose: PCI transport wrapper for Bosch C_CAN/D_CAN controllers.
- Important symbols: `struct c_can_pci_data` describes controller type, object count, register alignment, clock frequency, BAR, and optional reset callback; multiple read/write helpers implement 16-bit, 32-bit-aligned, and pure-32-bit access modes; `c_can_pci_probe()` wires those into `struct c_can_priv`.
- Dependencies: PCI core, C_CAN shared core exported helpers, and hardware-specific constants for the Intel PCH variant soft reset.
- Integration role: adapts PCI-discovered devices into the generic C_CAN core by selecting the right register map/access functions and clock rate.
- Risks: correctness depends on picking the right `reg_align` mode per device. Probe uses MSI opportunistically. Resource management is manual and must unwind in the right order.
- Study notes: most of the file is bus glue; the interesting part is how it abstracts register alignment differences without changing the shared core.

## `sources/bpf-next/drivers/net/can/c_can/c_can_platform.c`
- Purpose: platform-bus wrapper for C_CAN/D_CAN, including device-tree matching, register-access setup, clocks, runtime PM, and several RAMINIT implementations.
- Important symbols: platform read/write helpers, `c_can_hw_raminit()` and `c_can_hw_raminit_syscon()` for different D_CAN RAM initialization schemes, driver-data tables (`c_can_drvdata`, `dra7_dcan_drvdata`, `am3352_dcan_drvdata`), OF/platform match tables, and suspend/resume handlers.
- Dependencies: platform resources, OF/property APIs, clock framework, runtime PM, `syscon/regmap` for out-of-band RAMINIT control on TI SoCs, and the shared C_CAN core.
- Integration role: this is the non-PCI frontend used on SoCs. It chooses between C_CAN and D_CAN register maps and configures optional syscon RAMINIT based on DT properties.
- Risks: RAMINIT handling is SoC-specific and synchronized with a global spinlock; wrong DT `syscon-raminit` arguments or instance IDs will break initialization. D_CAN-only suspend/resume paths are explicitly unsupported for plain C_CAN.
- Study notes: focus on the probe switch over `drvdata->id`; that is where the file decides register layout, 32-bit access mode, and RAMINIT strategy.

## `sources/bpf-next/drivers/net/can/can327.c`
- Purpose: TTY line-discipline CAN driver for ELM327-compatible OBD-II adapters that expose CAN over ASCII AT commands.
- Important symbols: `struct can327` holds CAN state, TTY buffers, parser/transmit state machine, and rx-offload; `can327_init_script[]` defines the device bootstrap; `can327_send_frame()`, `can327_handle_prompt()`, `can327_parse_frame()`, `can327_ldisc_rx()`, and `can327_uart_side_failure()` implement the core protocol bridge.
- Dependencies: TTY line discipline APIs, workqueues for deferred TX flushing, Linux CAN core, `can_rx_offload`, and ASCII parsing/formatting of ELM327 command/response traffic.
- Integration role: bridges a serial ASCII protocol into a CAN netdevice. It configures the adapter via AT commands, monitors CAN traffic with `ATMA`, and serializes outgoing CAN frames into ELM327-specific commands.
- Risks: heavily state-machine-driven and defensive. Any UART corruption, illegal character, RX overflow, or unexpected adapter behavior can trip `uart_side_failure`, force bus-off semantics, and permanently block further communication until reopen. Parsing is heuristic because ELM327 outputs human-readable mixed traffic rather than a strict binary framing protocol.
- Study notes: this is not a normal memory-mapped CAN driver. The important mental model is “TTY protocol interpreter with CAN semantics,” not “controller register driver.” The comments around prompt handling and dummy-char recovery explain the control flow.

## `sources/bpf-next/drivers/net/can/cc770/Kconfig`
- Purpose: Kconfig menu for Bosch CC770 / Intel AN82527 CAN controller support.
- Important symbols/configuration: `CAN_CC770` enables the family; `CAN_CC770_ISA` selects the legacy ISA frontend; `CAN_CC770_PLATFORM` selects a generic platform-bus frontend.
- Dependencies: family depends on `HAS_IOMEM`; ISA frontend additionally requires `HAS_IOPORT`.
- Integration role: defines the selectable frontends for the CC770 family in the CAN subtree.
- Risks: none in code here; it is purely configuration metadata.
- Study notes: this file indicates the CC770 family has both legacy ISA and platform wrappers, similar to how C_CAN splits transport from core logic.

## `sources/bpf-next/drivers/net/can/cc770/Makefile`
- Purpose: build manifest for the CC770 CAN driver family.
- Important symbols/configuration: `obj-$(CONFIG_CAN_CC770) += cc770.o` for shared core, with `cc770_isa.o` and `cc770_platform.o` behind the corresponding frontend configs.
- Dependencies: mirrors the Kconfig structure for CC770.
- Integration role: shows the same “shared core plus bus wrappers” pattern used elsewhere in `drivers/net/can/`.
- Risks: no runtime logic; useful mainly for source navigation and symbol origin tracing.
- Study notes: if researching CC770 further, this file says the entry points of interest are the core `cc770.o` and two transport-specific wrappers.
