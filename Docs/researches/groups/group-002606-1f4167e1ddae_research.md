## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_ctrl.h`
- Purpose: hardware/firmware ABI map for the NFP net control BAR. It defines fixed offsets, feature bits, queue/ring register layouts, stats/mailbox/TLV regions, BPF load parameters, RSS/VXLAN configuration, and capability masks such as `NFP_NET_CFG_CTRL_*`, `NFP_NET_CFG_UPDATE_*`, `NFP_NET_CFG_RSS_*`, `NFP_NET_CFG_TLV_TYPE_*`, plus parsed TLV state in `struct nfp_net_tlv_caps`.
- Integration/risk/study notes: this header is the contract consumed across PF/VF init, ethtool, debug dump, representor, and datapath code; small mistakes in offsets, bit meanings, endian handling, or queue sizing directly corrupt device programming. Study the control-word aliases like `*_ANY`, TLV overwrite semantics for mailbox/stats, and the split between legacy fixed offsets and newer TLV capabilities.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_debugdump.c`
- Purpose: implements ethtool debug dump production from a firmware-provided TLV “dump spec” symbol (`_abi_dump_spec`). Core pieces are the aligned TLV structs, `nfp_traverse_tlvs()`, size calculation via `nfp_net_dump_calculate_size()`, and population via `nfp_net_dump_populate_buffer()`.
- Integration/risk/study notes: depends on runtime symbols, CPP/XPB register access, HWINFO, and firmware names (`nfp_rtsym_*`, `nfp_cpp_read`, `nfp_xpb_readl`, `nfp_hwinfo_*`, `nfp_mip_name`). Main risks are strict binary-layout requirements, big-endian TLV fields, buffer-size accounting, and partial-read error reporting; `nfp_dump_fwname()` copies bytes without explicitly writing the trailing NUL, so consumers should not assume zero-filled padding unless guaranteed elsewhere.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_debugfs.c`
- Purpose: exposes per-vNIC/per-queue debugfs views for RX, TX, and XDP rings. `nfp_rx_q_show()` and `__nfp_tx_q_show()` dump descriptor contents, queue pointers, DMA addresses, and XSK-vs-page-frag state.
- Integration/risk/study notes: depends on `struct nfp_net[_r_vector|_rx_ring|_tx_ring]`, queue controller pointer reads, and DP-specific TX descriptor printers via `nfp_net_debugfs_print_tx_descs()`. Access is guarded with `rtnl_lock()` and runtime checks, but it is still a low-level diagnostic surface tightly coupled to in-memory ring layout and should be read as debugging, not stable ABI.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_dp.c`
- Purpose: common datapath ring lifecycle code. It allocates/maps RX buffers (`nfp_net_rx_alloc_one()`), initializes ring metadata, allocates/frees TX and RX rings, writes ring hardware config (`nfp_net_*_ring_hw_cfg_write()`), clears queue programming, and provides top-level TX/control TX and VLAN strip helpers.
- Integration/risk/study notes: relies on DP ops indirection from `struct nfp_dp_ops`, control-BAR register macros from `nfp_net_ctrl.h`, XSK helpers, DMA APIs, XDP RXQ registration, and queue-controller bars. Risks are classic ring/DMA failure-path bugs, XSK vs normal-RX split behavior, descriptor-count power-of-two assumptions, and feature interactions such as metadata VLAN stripping vs legacy descriptor VLAN flags.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_dp.h`
- Purpose: shared datapath helper header. It defines DMA map/sync/unmap helpers for RX buffers, ring-space tests such as `nfp_net_tx_full()`, interrupt unmasking, DP version enum, and the `struct nfp_dp_ops` vtable for NFD3/NFDK-specific implementations.
- Integration/risk/study notes: every fast-path implementation depends on these helpers matching the RX buffer layout (`NFP_NET_RX_BUF_HEADROOM`, `NFP_NET_RX_BUF_NON_DATA`) and queue semantics. Study the ops contract carefully: common code assumes the implementation provides correct TX reset/free/allocation semantics and debugfs TX descriptor printing.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_ethtool.c`
- Purpose: main ethtool surface for vNICs and representor-like ports. It covers driver info, ringparam/channel/coalesce configuration, stats enumeration and collection, RSS key/indir/field control, flow-steering rule translation, BAR register dumps, debug dump plumbing, module EEPROM access, link/FEC/pause settings, MAC EEPROM emulation through NSP HWINFO, and self-tests.
- Integration/risk/study notes: this file bridges many subsystems: BAR stats via `nfp_net_ctrl.h`, TLV stats (`nn->tlv_caps`), NSP/ETH table management, SR-IOV-like flow rules, debug dumps, and per-app port stats. Risks are high because user-triggered control paths reprogram hardware live; pay attention to bounds/rounding in ring/channel changes, supported-mask validation in RX flow rules, and the dual legacy-vs-TLV stats path.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_main.c`
- Purpose: PF-side driver orchestration. It maps firmware symbols/BARs, validates firmware ABI and stride, allocates vNIC objects, allocates/distributes MSI-X, initializes the app/control-vNIC, registers devlink/debugfs/shared-buffer state, starts/stops the app, and refreshes external port tables.
- Integration/risk/study notes: this is the central bring-up/teardown path tying together `nfp_app`, port/devlink registration, symbol-table access, shared buffer registration, and queue/control BAR mappings. Risks are resource-ordering and lifetime bugs across probe/remove, workqueue-driven port refresh, and firmware-version gating; the file is the best study entry for ownership and initialization order.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_repr.c`
- Purpose: representor netdev implementation for physical ports, PFs, and VFs. It provides TX forwarding by attaching `metadata_dst`, host-hit/per-CPU stats, MTU/open/stop handling delegated to the app, feature inheritance/fixup from the lower PF netdev, and representor lifecycle helpers for alloc/init/clean/resync.
- Integration/risk/study notes: depends on app callbacks, port objects, representor capability bits from `nn->tlv_caps.repr_cap`, and switch-facing stats read either from MAC stats or vNIC control BARs. Key risks are RCU/lifetime handling of representor arrays, feature mismatches with the lower device, and the representor stats model mixing offloaded switch counters with host-hit CPU counters.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_repr.h`
- Purpose: representor type definitions. It declares `struct nfp_reprs`, per-CPU host-hit stats, `struct nfp_repr`, representor type enum, and the public lifecycle/accessor APIs.
- Integration/risk/study notes: this header is the small ownership/ABI boundary for representor management. Study `reprs[] __counted_by(num_reprs)` and the distinction between physical-port, PF, and VF representors, since later code uses that to decide stats source, naming, and cleanup behavior.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_sriov.c`
- Purpose: PF-side VF configuration operations exposed through app hooks: set/get VF MAC, VLAN/QoS/proto, min/max rate, spoof-check, trust, and link state. The implementation writes into a firmware-owned VF config table/mailbox and triggers `NFP_NET_CFG_UPDATE_VF`.
- Integration/risk/study notes: depends on `vfcfg_tbl2` layout from `nfp_net_sriov.h`, app/PF state, and a “first vNIC” reconfig signal path. Risks are firmware capability gating, VF-index validation, endianness of packed MAC/VLAN fields, and the mailbox-style update protocol where host memory writes must match firmware expectations exactly.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_sriov.h`
- Purpose: fixed layout for the VF config mailbox/table ABI. It defines capability bits, update bits, per-VF field offsets, control bitfields, VLAN/rate field masks, and public prototypes for VF configuration helpers.
- Integration/risk/study notes: this header is purely ABI-critical. Study how `NFP_NET_VF_CFG_MB_*` and `NFP_NET_VF_CFG_*` fields line up with the read/write patterns in `nfp_net_sriov.c`; any mismatch breaks PF-to-firmware SR-IOV management.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_xsk.c`
- Purpose: AF_XDP zero-copy support on RX, plus pool install/wakeup plumbing. It stashes `xdp_buff` state into ring software descriptors, fills the RX freelist from `xsk_buff_pool`, frees/drops XSK-backed buffers, maps/unmaps pool DMA, and reconfigures the datapath when a pool is added or removed.
- Integration/risk/study notes: depends on XDP/XSK kernel APIs, ring geometry helpers, cloned DP reconfiguration, and firmware requirements (`rx_offset == DYNAMIC`, chained metadata enabled, no NFDK support). Risks are pool lifetime vs reconfiguration, DMA mapping correctness, and queue wakeup assumptions during interface transitions.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_net_xsk.h`
- Purpose: small AF_XDP helper header. It exposes queue-space helpers, XSK-pool presence checks, and the public APIs for RX buffer cleanup, freelist fill, pool setup, and wakeup.
- Integration/risk/study notes: the inline helpers encode ring-full/space semantics used by XSK code paths; incorrect assumptions here would break producer/consumer accounting. It is also the only visible place where “XSK active” is defined as `xdp_prog && xsk_pools[qid]`.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_netvf_main.c`
- Purpose: VF PCI driver entry point. It probes the VF PCI device, maps the control BAR and queue BARs, validates firmware ABI/stride, sizes queue mappings from firmware-advertised ring counts, allocates/initializes the `nfp_net` netdev, reads the VF MAC from the control BAR, allocates IRQs, and tears everything down on remove.
- Integration/risk/study notes: this is the VF analogue of PF bring-up but without app/devlink/shared-buffer orchestration. The main risks are BAR sizing/offset math, overlapping TX/RX BAR mapping cases, and strict dependence on the control-BAR ABI from `nfp_net_ctrl.h`.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_port.c`
- Purpose: common port abstraction helpers. It resolves `struct nfp_port` from either a vNIC or representor netdev, exposes parent-ID and phys-port-name lookups, delegates TC setup to the app, prevents disabling HW TC with active offloads, handles lazy ETH-table refresh, and toggles physical port configured state.
- Integration/risk/study notes: depends on both netdev families (`nfp_net` and `nfp_repr`), ETH table state, and app callbacks. The important study point is the lazy refresh path via `NFP_PORT_CHANGED`, because many ethtool and port operations implicitly refresh physical-port state before answering.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_port.h`
- Purpose: declares the shared port model. `struct nfp_port` unifies external physical ports and logical PF/VF vNIC ports, with type/flags, devlink port, ETH-table state, MAC-stats pointer, speed bitmap, and vNIC identity fields.
- Integration/risk/study notes: this header defines the semantic split later used everywhere: physical ports have `eth_port`/`eth_stats`, while PF/VF logical ports carry `vnic` and PCI identity. The MAC-stats offsets at the bottom are another firmware ABI surface used by ethtool and representor stats.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfp_shared_buf.c`
- Purpose: devlink shared-buffer registration and pool get/set support. It reads a firmware-described shared-buffer table from a runtime symbol, registers each shared buffer with devlink, and uses mailbox commands (`NFP_MBOX_POOL_GET/SET`) to read or reconfigure pool properties.
- Integration/risk/study notes: depends on mailbox support (`pf->mbox`), runtime symbols, little-endian firmware descriptors, and devlink SB APIs. Risks are unit-size conversions, short mailbox replies, and keeping host-side registered shared-buffer metadata consistent with the firmware table.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/crc32.h`
- Purpose: tiny utility for POSIX CRC32. `crc32_posix_end()` extends a big-endian CRC with the encoded total length and inverts the result; `crc32_posix()` is the one-shot wrapper.
- Integration/risk/study notes: comments in `nfp.h` show resource keys are POSIX CRC32 of 8-byte strings, so this helper likely underpins firmware resource lookup logic elsewhere. The important detail is that this is not plain `crc32_be(data)`; the length post-processing matters.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp.h`
- Purpose: central public declarations for NFP core access layers. It exposes HWINFO readers/lookups, low-level NSP config/identify/sensor functions, and resource-acquisition APIs plus well-known resource-name strings (`"nfp.info"`, `"arm.diag"`, `"mac.stat"`, etc.).
- Integration/risk/study notes: higher-level driver code uses this header as the narrow interface to firmware resources and management services. Study it as an index of subsystems rather than an implementation file: HWINFO, NSP, and resource tables are the three major control-plane dependencies.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp6000/nfp6000.h`
- Purpose: NFP6000 CPP-target and addressing definitions. It names target IDs, memory-island constants, push/pull encoding helpers, MU locality bit selection, and declares address-translation helpers like `nfp_target_cpp()`.
- Integration/risk/study notes: this is low-level binary/tooling-relevant hardware definition material used by CPP/CSR access paths such as the debug-dump code. Risks are purely ABI/encoding related: wrong target IDs or locality math will misaddress hardware.

## `sources/bpf-next/drivers/net/ethernet/netronome/nfp/nfpcore/nfp6000/nfp_xpb.h`
- Purpose: NFP6000 XPB address-construction macros. It provides overlay/island/device address composition helpers used to form XPB register addresses from island/slave/device IDs.
- Integration/risk/study notes: this is a compact hardware-addressing header that supports register-access code elsewhere, especially anything dealing with XPB CSR reads. Study it alongside `NFP_CPP_TARGET_ISLAND_XPB` and the debug-dump XPB path to understand how logical island/device IDs become physical register offsets.
