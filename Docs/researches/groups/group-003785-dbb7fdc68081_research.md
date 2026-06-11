## `sources/bpf-next/include/linux/mlx5/driver.h`
- Purpose: central internal header for the mlx5 core driver. It defines the device object model, command interface state, health/page allocation/SR-IOV/LAG/RoCE support structures, register IDs, and a large set of exported core helpers.
- Important symbols/configuration: `struct mlx5_core_dev` is the top-level device state; `struct mlx5_priv` holds subsystem-private runtime state; `struct mlx5_cmd` and `struct mlx5_cmd_work_ent` model firmware command transport; `struct mlx5_core_health` covers health polling/reporting; `struct mlx5_core_sriov`, `struct mlx5_core_roce`, `struct mlx5e_resources`, `struct mlx5_rl_table`, and `struct mlx5_uars_page` cover major feature areas. Config-gated members and helpers exist for `CONFIG_MLX5_SF`, `CONFIG_MLX5_SF_MANAGER`, `CONFIG_MLX5_FPGA`, `CONFIG_MLX5_MACSEC`, and `CONFIG_PCIE_TPH`.
- Dependencies: pulls in broad kernel infrastructure (`pci`, IRQs, workqueues, semaphores, xarray, notifier chains, devlink, auxiliary bus, debugfs-related types) plus mlx5-specific headers such as `device.h`, `doorbell.h`, and `eq.h`.
- Integration role: this is the shared contract used by higher-level mlx5 subsystems, including event queues, flow steering, eswitch, LAG, MACsec, RoCE, devlink health, and command execution. The many exported prototypes make it the main glue header across the mlx5 tree.
- Risks: very high coupling and config-dependent layout; many fields require strict lock/order discipline (`alloc_lock`, `token_lock`, `pci_status_mutex`, `intf_state_mutex`, notifier chains, multiple semaphores). Inline helpers encode hardware-facing arithmetic and bit slicing (`mkey`, fragmented buffers, port/gid calculations), so off-by-one or capability misuse would be easy. Some functionality degrades to stubs or `-EOPNOTSUPP` under config switches, which callers must handle.
- Study notes: trace code outward from `mlx5_core_dev` into `caps`, `cmd`, and `priv`. Separate capability-gated behavior from unconditional state. The inline helpers around firmware revision reads, fragmented WQE addressing, RoCE state, eswitch manager detection, and multi-port detection are worth learning because they express common policy decisions reused by many callers.

## `sources/bpf-next/include/linux/mlx5/eq.h`
- Purpose: event queue API for mlx5, covering generic EQ creation/destruction, enable/disable, EQE access, and consumer index maintenance.
- Important symbols/configuration: `MLX5_NUM_CMD_EQE`, `MLX5_NUM_ASYNC_EQE`, and `MLX5_NUM_SPARE_EQE` size command/async/spare queue regions. `struct mlx5_eq_param` packages queue depth, event mask, and bound IRQ. `struct mlx5_nb` wraps a `notifier_block` with an mlx5 event type, and `MLX5_NB_INIT` binds a handler to `MLX5_EVENT_TYPE_*`.
- Dependencies: depends on opaque `struct mlx5_eq`, `struct mlx5_irq`, and `struct mlx5_core_dev`, and on the kernel notifier framework.
- Integration role: provides the low-level EQ control surface used by the core driver to receive firmware events and route them into notifier-based dispatch.
- Risks: `mlx5_eq_update_cc()` documents a strict servicing rule: callers must update the consumer index frequently enough to avoid HCA overflow, and the helper resets the local `cc` accumulator when it reaches the spare threshold. Missing that contract would be a functional bug under interrupt load.
- Study notes: distinguish `mlx5_eq_enable()/disable()` using raw `notifier_block` from `driver.h`’s higher-level mlx5 notifier registration helpers. The `mlx5_nb` wrapper is the small but important bridge between generic Linux notifiers and mlx5 event typing.

## `sources/bpf-next/include/linux/mlx5/eswitch.h`
- Purpose: eswitch/representor interface header for mlx5, defining mode constants, representor operations, metadata encoding helpers, and config-dependent eswitch accessors.
- Important symbols/configuration: `MLX5_ESWITCH_MANAGER(mdev)` checks the capability bit. `struct mlx5_eswitch_rep_ops` defines representor lifecycle and event hooks; `struct mlx5_eswitch_rep` stores per-vport representor state for `REP_ETH` and `REP_IB`. `CONFIG_MLX5_ESWITCH` gates the real metadata/mode API; otherwise callers get inline fallbacks returning legacy mode, zero, `false`, or `NULL`.
- Dependencies: includes `driver.h`, `vport.h`, and `devlink.h`.
- Integration role: this is the handoff layer between mlx5 core/eswitch management and higher-level representor consumers. It also documents how vport identity is encoded into steering metadata registers C0 and C1.
- Risks: the Reg C0/C1 bit layout is compact and easy to misuse; PF/vport/user-data/tunnel/zone fields share fixed-width slices and reserved values. The config-disabled fallbacks are safe to compile against but can hide missing feature support if callers assume real behavior. `mlx5_eswitch_manager_vport()` is documented as valid only for eswitch managers.
- Study notes: the most useful part is the metadata packing commentary. Learn the representor state machine (`UNREGISTERED`/`REGISTERED`/`LOADED`) and the distinction between legacy mode and switchdev/offloads mode, since many call paths branch on those helpers.

## `sources/bpf-next/include/linux/mlx5/fs.h`
- Purpose: primary flow steering API header, defining namespaces, flow tables/groups/rules, destinations, actions, counters, header modification, packet reformat, and root-namespace utilities.
- Important symbols/configuration: `enum mlx5_flow_namespace_type` and `enum fs_flow_table_type` define the steering topology. `struct mlx5_flow_table_attr`, `struct mlx5_flow_spec`, `struct mlx5_flow_destination`, and `struct mlx5_flow_act` are the core rule-building data structures. `MLX5_FLOW_CONTEXT_ACTION_*` and table flags (`MLX5_FLOW_TABLE_*`) expose hardware action and table-mode bits. `MLX5_DECLARE_FLOW_ACT` provides a forward-destination default initializer.
- Dependencies: includes `driver.h` and `mlx5_ifc.h`; uses many opaque mlx5 steering objects plus RDMA/IB-related counter types.
- Integration role: shared steering contract for NIC RX/TX, eswitch ingress/egress/FDB, sniffer, RDMA, IPsec, MACsec, LAG demux, and related offload pipelines.
- Risks: many APIs imply ownership/lifetime rules not expressed by the types alone (`modify_hdr`, `pkt_reformat`, counters, flow groups, flow tables). The destination structure uses a tagged union, so type/value mismatches are easy. There is an apparent interface/comment tension: the comment above `mlx5_add_flow_rules()` says “Single destination per rule” while the function accepts `dest` plus `num_dest`, so readers need implementation context before assuming semantics.
- Study notes: read this as a layered model: namespace -> flow table -> flow group -> flow rule. The leftover-table helper, auto-grouping attributes, and explicit support for reformat/crypto/ASO actions show where policy is pushed into table creation versus per-rule actions.

## `sources/bpf-next/include/linux/mlx5/fs_helpers.h`
- Purpose: small inline helpers for recognizing whether a flow-spec match describes an outer IPv4 or IPv6 flow.
- Important symbols/configuration: `_mlx5_fs_is_outer_ipv_flow()` is the shared implementation; `mlx5_fs_is_outer_ipv4_flow()` and `mlx5_fs_is_outer_ipv6_flow()` are typed wrappers. The helper handles two hardware encodings: direct `outer_ip_version` matching when supported, or exact ethertype matching otherwise.
- Dependencies: includes `mlx5_ifc.h` and relies on mlx5 capability/match accessor macros (`MLX5_CAP_FLOWTABLE_NIC_RX`, `MLX5_ADDR_OF`, `MLX5_GET`) plus Ethernet protocol constants.
- Integration role: convenience logic for steering code that needs to branch on IPv4/IPv6 based on match criteria buffers instead of parsed packets.
- Risks: behavior is capability-sensitive; callers may get different classification paths depending on `ft_field_support.outer_ip_version`. Invalid `version` values return `false`. Exact-match assumptions (`0xffff` for ethertype, `0xf` for IP version) are strict and tied to hardware match encoding.
- Study notes: the important detail is that the helper inspects both match criteria and match value buffers, not just the value. This is a good example of how mlx5 flow code treats “field is matched” and “field equals X” as separate conditions.

## `sources/bpf-next/include/linux/mlx5/lag.h`
- Purpose: narrow public header for mlx5 LAG demux flow-table operations.
- Important symbols/configuration: `mlx5_lag_demux_init()`, `mlx5_lag_demux_cleanup()`, `mlx5_lag_demux_rule_add()`, `mlx5_lag_demux_rule_del()`, and `mlx5_lag_get_dev_seq()`.
- Dependencies: only `linux/types.h` plus forward declarations for `mlx5_core_dev`, `mlx5_flow_table`, and `mlx5_flow_table_attr`.
- Integration role: exposes the minimum API needed for callers to create and manage LAG demultiplexing rules, with flow-table attributes passed in from the steering layer.
- Risks: this header carries no visible lifetime, locking, or ownership detail, so correct sequencing depends entirely on implementations elsewhere. The API shape suggests stateful setup/teardown discipline around rule programming.
- Study notes: pair this with `fs.h` and `driver.h` when studying LAG, because this file only exposes the top-level hooks and not the underlying steering mechanics.

## `sources/bpf-next/include/linux/mlx5/macsec.h`
- Purpose: optional MACsec header exposing RoCE-related MACsec flow programming helpers when `CONFIG_MLX5_MACSEC` is enabled.
- Important symbols/configuration: `struct mlx5_macsec_event_data` packages `macsec_fs`, `macdev`, a flow-steering id, and TX/RX direction. The four function prototypes separate generic RoCE rule add/delete from SA-specific rule add/delete.
- Dependencies: the file itself does not include the types it uses (`sockaddr`, `list_head`, `u32`, `bool`, `mlx5_macsec_fs`), so it depends on prior/transitive includes at use sites.
- Integration role: bridges MACsec flow steering with RoCE address/GID handling, using caller-supplied TX/RX rule lists and MACsec FS context.
- Risks: the entire API disappears when `CONFIG_MLX5_MACSEC` is off, so callers must guard usage. The loose typing around `void *macdev` and external rule lists means ownership and list consistency are easy places for mistakes.
- Study notes: the visible split is between coarse RoCE rule management and per-SA rule management. Directionality is explicit (`is_tx`), and GID index appears to be a key lookup input across the add/delete paths.
