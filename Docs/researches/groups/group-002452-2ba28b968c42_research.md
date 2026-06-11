## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dprtc-cmd.h`
- Purpose: management-complex (MC) command ABI for DPRTC, defining command IDs, version encoding, and packed request/response payload layouts.
- Important symbols: `DPRTC_CMD_BASE_VERSION`, `DPRTC_CMD_VERSION_2`, `DPRTC_CMD()/DPRTC_CMD_V2()`, IRQ command IDs, and packed structs like `dprtc_cmd_open`, `dprtc_cmd_set_irq_mask`, `dprtc_rsp_get_irq_status`.
- Dependencies: Linux endian types (`__le32`) and a caller that copies these structs into `fsl_mc_command.params`.
- Integration role: low-level wire format consumed by `dprtc.c`; the API header `dprtc.h` exposes the semantic operations while this file fixes the binary layout.
- Risks: packed MC ABI means field order, size, and endianness are critical; `SET_IRQ_MASK` alone uses command version 2, so mismatched firmware/API versions are a compatibility hotspot.
- Study notes: map each command struct here to its producer/consumer in `dprtc.c`; verify where request structs are reused as response buffers.

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dprtc.c`
- Purpose: thin MC client wrappers for DPRTC session management and interrupt control.
- Important symbols: `dprtc_open/close`, `dprtc_set/get_irq_enable`, `dprtc_set/get_irq_mask`, `dprtc_get/clear_irq_status`.
- Dependencies: `<linux/fsl/mc.h>` for `mc_encode_cmd_header`, `mc_send_command`, `mc_cmd_hdr_read_token`; local ABI headers `dprtc.h` and `dprtc-cmd.h`.
- Integration role: converts typed driver calls into MC command headers plus packed payloads, then decodes returned token/status/mask values.
- Risks: all correctness depends on matching `cmd.params` casting with the packed ABI; callers must pass initialized `status` into `dprtc_get_irq_status()` because it is sent to firmware before being overwritten by the reply.
- Study notes: this file is intentionally minimal; the main value is understanding the MC command flow and endian conversion pattern.

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dprtc.h`
- Purpose: public DPRTC control API declaration for the DPAA2 driver stack.
- Important symbols: `DPRTC_MAX_IRQ_NUM`, `DPRTC_IRQ_INDEX`, event bits `DPRTC_EVENT_PPS/ETS1/ETS2`, and function prototypes matching `dprtc.c`.
- Dependencies: forward declaration of `struct fsl_mc_io`; relies on standard kernel integer types.
- Integration role: semantic interface layer above `dprtc-cmd.h`; other code should include this instead of depending on packed MC structs directly.
- Risks: only one IRQ index is exposed; event masks are raw bit constants with no type safety.
- Study notes: treat this as the stable API surface and `dprtc-cmd.h` as the unstable transport detail.

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpsw-cmd.h`
- Purpose: MC command ABI for the DPAA2 L2 switch object (DPSW), covering object lifecycle, IRQs, VLAN/FDB/ACL/control-if/link operations, and attribute responses.
- Important symbols: version macros `DPSW_CMD_ID/DPSW_CMD_V2`, command IDs, bitfield helpers `dpsw_set_field/dpsw_get_field`, and a large set of packed structs such as `dpsw_rsp_get_attr`, `dpsw_cmd_vlan_add_if`, `dpsw_cmd_fdb_multicast_op`, `dpsw_cmd_acl_entry`.
- Dependencies: `dpsw.h` for limits like `DPSW_MAX_IF`, `DPSW_MAX_DPBP`; kernel bit macros like `GENMASK`.
- Integration role: defines the binary contract used by `dpsw.c`; fields smaller than a byte are encoded through shift/size macros instead of C bitfields.
- Risks: duplicated macro names like `DPSW_COMPONENT_TYPE_SHIFT/SIZE` appear twice; harmless if identical, but a maintenance smell. Many commands use bitmaps or reversed MAC byte order, so ABI mistakes can be subtle.
- Study notes: follow the packed structs by feature area: IRQ, interface config, VLAN, FDB, control interface, ACL, reflection.

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpsw.c`
- Purpose: host-side MC client implementation for DPSW control and configuration.
- Important symbols: helper `build_if_id_bitmap()`, object/session functions, interface and VLAN/FDB operations, control-if operations, ACL preparation/add/remove, reflection support, and API version query.
- Dependencies: `<linux/fsl/mc.h>`, `dpsw.h`, `dpsw-cmd.h`; uses the bitfield helpers and packed request/response layouts extensively.
- Integration role: translates higher-level switch configuration calls into MC commands; this is the executable half of the API defined by `dpsw.h`.
- Risks: `build_if_id_bitmap()` silently ignores interface IDs `>= DPSW_MAX_IF` and truncates to at most `DPSW_MAX_IF` entries. Several paths reverse MAC-byte order when talking to firmware, which is easy to break if copied incorrectly. `dpsw_ctrl_if_set_pools()` ORs into `backup_pool_mask` without an explicit zero-init of the field beyond the zeroed command object.
- Study notes: the file is mostly boilerplate, but three areas deserve extra attention: interface bitmap encoding, MAC endianness/reversal for FDB commands, and ACL key preparation into DMA-visible memory.

## `sources/bpf-next/drivers/net/ethernet/freescale/dpaa2/dpsw.h`
- Purpose: exported DPSW API and data model for DPAA2 switch control.
- Important symbols: switch options, enums for component/flooding/broadcast modes, IRQ indices/events, `struct dpsw_attr`, control-if queue/pool structs, link/TCI/STP/FDB/VLAN/ACL/reflection types, and all function prototypes implemented in `dpsw.c`.
- Dependencies: forward declaration of `struct fsl_mc_io`; kernel integer and bit macro usage in constants like `BIT(0)`.
- Integration role: type-safe front door for switch management, with `dpsw-cmd.h` hidden as transport detail.
- Risks: several enums intentionally alias values, e.g. `DPSW_STP_STATE_DISABLED` and `DPSW_STP_STATE_BLOCKING` are both `0`, so consumers must rely on semantic context. Many structs expose raw arrays of `DPSW_MAX_IF`, which pushes validation burden to callers.
- Study notes: read this first for semantics, then `dpsw-cmd.h` for encoding, then `dpsw.c` for command flow.

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/Kconfig`
- Purpose: build-time feature matrix for ENETC/NETC Ethernet drivers and related support modules.
- Important symbols/configuration: `FSL_ENETC_CORE`, `NXP_ENETC_PF_COMMON`, `NXP_NETC_LIB`, `FSL_ENETC`, `NXP_ENETC4`, `FSL_ENETC_VF`, `FSL_ENETC_IERB`, `FSL_ENETC_MDIO`, `FSL_ENETC_PTP_CLOCK`, `FSL_ENETC_QOS`, `NXP_NETC_BLK_CTRL`.
- Dependencies: explicit `depends on` and `select` chains tie PF/VF/PTP/QoS support to PCI, MSI, phylink, MDIO, PTP, and optional NTMP support.
- Integration role: determines which object files from `Makefile` are built and which feature blocks are compiled in `enetc.h` and related sources.
- Risks: `select` usage can force large dependency sets; `FSL_ENETC_PTP_CLOCK` defaults `y` only under specific parent configs, so timestamp code paths must still handle absence cleanly.
- Study notes: useful when interpreting `#ifdef CONFIG_*` paths, especially debugfs, QoS, NTMP, and PTP feature availability.

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/Makefile`
- Purpose: maps Kconfig selections to module/object composition.
- Important symbols/configuration: composite objects like `fsl-enetc-core-y := enetc.o enetc_cbdr.o enetc_ethtool.o`, optional additions `fsl-enetc-$(CONFIG_PCI_IOV) += enetc_msg.o`, `nxp-enetc4-$(CONFIG_DEBUG_FS) += enetc4_debugfs.o`.
- Dependencies: directly mirrors Kconfig symbols; `enetc.o` is core logic reused by PF/VF-related modules through shared objects.
- Integration role: shows packaging boundaries: common core, PF common, NTMP library, PF/VF drivers, MDIO, PTP, block control.
- Risks: debugfs support for ENETC4 is compile-time optional and module-local; missing `CONFIG_DEBUG_FS` removes those interfaces entirely.
- Study notes: this file is the quickest way to see which source files form each loadable module.

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc.c`
- Purpose: core ENETC datapath and lifecycle implementation: Tx/Rx rings, DMA mapping, XDP, GSO/TSO/LSO, timestamping, interrupts/NAPI, resource allocation, PCI probe/remove, and reconfiguration.
- Important symbols: datapath helpers (`enetc_map_tx_buffs`, `enetc_clean_tx_ring`, `enetc_clean_rx_ring`, XDP helpers), lifecycle (`enetc_open/close/start/stop`), ring/MSI setup, timestamp handlers, `enetc_configure_si`, `enetc_alloc_msix`, `enetc_pci_probe`, and driver-data tables (`enetc_pf_data`, `enetc4_pf_data`, etc.).
- Dependencies: `enetc.h`, Linux net/core APIs, DMA APIs, XDP, phylink, DIM, PTP helpers, and register helpers/macros from `enetc_hw.h`/`enetc4_hw.h` through `enetc.h`.
- Integration role: central engine shared across ENETC PF/VF flavors. It binds PCI resources to ring abstractions, moves packets, manages hardware offloads, and exposes shared helpers exported to other ENETC modules.
- Risks: very high state complexity around DMA ownership and page lifetime, especially across XDP_TX/XDP_REDIRECT/RX recycling. Timestamping has two distinct modes with lock/queueing for one-step sync packets. Reconfiguration reallocates rings live; failures must preserve a restartable state. Ring index and descriptor ownership bugs here would be catastrophic.
- Study notes: read by subsystem: `open/start`, Tx fast path, Rx fast path, XDP path, teardown/reconfigure, then MSI/NAPI. Track `struct enetc_tx_swbd` and `struct enetc_rx_swbd` lifetimes carefully.

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc.h`
- Purpose: shared ENETC core interface and data structures for rings, software descriptors, SI/device metadata, offload flags, and exported helpers.
- Important symbols: `struct enetc_tx_swbd`, `struct enetc_rx_swbd`, `struct enetc_bdr`, `struct enetc_bdr_resource`, `struct enetc_si`, `struct enetc_ndev_priv`, `struct enetc_int_vector`, offload enums `ENETC_F_*`, helper inlines for ring indexing and RX BD access, and many exported function prototypes.
- Dependencies: broad kernel networking headers, NTMP, phylink, DIM, XDP, plus `enetc_hw.h` and `enetc4_hw.h`.
- Integration role: foundational header tying together core datapath, control ring, QoS, ethtool, timestamp, and PCI-facing code. Most ENETC source files depend on this layout.
- Risks: cacheline-sensitive structures and bitfields make layout changes dangerous. `union` use in software descriptors and SI state requires strict discipline about which members are valid in each mode. Feature presence depends partly on Kconfig and partly on runtime `hw_features`.
- Study notes: understand this file before `enetc.c`; it defines nearly all important invariants and ownership models.

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc4_debugfs.c`
- Purpose: debugfs introspection for ENETC4 MAC filtering state.
- Important symbols: `enetc_show_si_mac_hash_filter`, `enetc_mac_filter_show`, `enetc_create_debugfs`, `enetc_remove_debugfs`.
- Dependencies: debugfs/seq_file APIs, `enetc_pf.h`, `enetc4_debugfs.h`, ENETC4 register macros, and NTMP query API `ntmp_maft_query_entry`.
- Integration role: optional diagnostics layer for ENETC4 PF builds with `CONFIG_DEBUG_FS`; exposes a `mac_filter` file under a per-netdev debugfs directory.
- Risks: debugfs reads query live hardware and NTMP tables; failures are surfaced directly from `ntmp_maft_query_entry()`. Output depends on PF-private data obtained via `enetc_si_priv(si)`, so layout coupling exists.
- Study notes: useful for understanding how SI promiscuous mode, hash filters, and MAC address filter table entries are represented in hardware.

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc4_debugfs.h`
- Purpose: compile-time wrapper for ENETC4 debugfs hooks.
- Important symbols: `enetc_create_debugfs`, `enetc_remove_debugfs`, with real declarations under `CONFIG_DEBUG_FS` and empty inline stubs otherwise.
- Dependencies: `IS_ENABLED(CONFIG_DEBUG_FS)` and `struct enetc_si`.
- Integration role: lets callers invoke debugfs setup/teardown unconditionally without extra preprocessor clutter.
- Risks: none beyond the standard “stubbed-out feature” pattern; behavior disappears entirely when debugfs is disabled.
- Study notes: standard kernel optional-feature header.

## `sources/bpf-next/drivers/net/ethernet/freescale/enetc/enetc4_hw.h`
- Purpose: ENETC4-specific hardware register map and bitfield definitions, complementing the older `enetc_hw.h`.
- Important symbols: vendor/device IDs, SI/port/MAC register offsets, bit masks like `ECAPR*`, `PSIPMMR_*`, `PM_CMD_CFG_*`, `PM_SINGLE_STEP_*`, LSO flag-mask registers, pseudo-MAC counters, and interface-mode definitions.
- Dependencies: generic bit helpers like `BIT`, `GENMASK`, `FIELD_PREP`; included by `enetc.h`.
- Integration role: hardware ABI description used by core code and ENETC4-specific features such as LSO flag masking, debugfs MAC filter inspection, pseudo-MAC handling, and one-step timestamp register programming.
- Risks: register definitions are effectively hardware ABI; incorrect masks or offsets would corrupt device programming. This file mixes capability, configuration, statistics, and pseudo-MAC register blocks, so careful scoping matters during review.
- Study notes: use this alongside call sites in `enetc.c` and ENETC4-specific files; focus first on the registers actually referenced in the provided sources.
