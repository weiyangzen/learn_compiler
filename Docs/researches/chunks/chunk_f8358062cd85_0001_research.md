# Chunk Research: chunk_f8358062cd85_0001

Source: `sources/linux/drivers/net/ethernet/mellanox/mlxsw/reg.h`
Line range: 1-8859

## Scope

This chunk is the first large portion of `reg.h`, a Mellanox `mlxsw` register layout header. It defines register metadata, payload lengths, generated field accessors via `MLXSW_ITEM*` macros, enums for field values, and static inline helpers that pack or unpack binary register payloads for the driver core and Spectrum-family subdrivers.

The chunk spans the file prologue through the start of `RIGR2`. It covers switch, FDB, VLAN, flooding, LAG, policy engine / ACL, QoS, physical port, host trap, router, tunnel decap, and part of multicast router interface-group register definitions. It ends mid-register at `RIGR2`, so the final fields and helper functions for that register are outside this chunk.

## Register API Model

The public API exposed by this header is macro-driven:

- `struct mlxsw_reg_info` describes each register with ID, byte length, and symbolic name.
- `MLXSW_REG_DEFINE(name, id, len)` emits a `static const struct mlxsw_reg_info mlxsw_reg_<name>`.
- `MLXSW_REG(type)`, `MLXSW_REG_LEN(type)`, and `MLXSW_REG_ZERO(type, payload)` let callers obtain register descriptors, payload lengths, and zero initialized payloads.
- `MLXSW_ITEM32`, `MLXSW_ITEM64`, `MLXSW_ITEM16_INDEXED`, `MLXSW_ITEM32_INDEXED`, `MLXSW_ITEM_BUF`, `MLXSW_ITEM_BUF_INDEXED`, `MLXSW_ITEM_BIT_ARRAY`, and `MLXSW_ITEM32_LP` define typed `get`, `set`, `memcpy_to`, `memcpy_from`, or bit-array accessors. These are implemented by `item.h` and operate on big-endian register payload layouts.
- Static inline `mlxsw_reg_*_pack()` and `mlxsw_reg_*_unpack()` helpers are convenience builders around the generated field accessors. They typically clear the payload, set index/op fields, then set RW fields.

The control-flow pattern is intentionally shallow: these helpers do not perform I/O and do not call firmware directly. They prepare or decode byte buffers consumed elsewhere by the mlxsw register access path.

## Major API Groups

### Base Switch and FDB Registers

The opening section defines switch-wide and FDB-related registers:

- `SGCR`, `SPAD`, `SSPR`, and `SFDAT` configure switch capabilities, base MAC address, system-port mapping, and FDB aging.
- `SFD` defines bulk FDB query/write operations. It supports unicast, LAG unicast, multicast, and unicast tunnel records with helpers such as `mlxsw_reg_sfd_pack()`, `mlxsw_reg_sfd_uc_pack()`, `mlxsw_reg_sfd_uc_lag_pack()`, `mlxsw_reg_sfd_mc_pack()`, `mlxsw_reg_sfd_uc_tunnel_pack4()`, and `mlxsw_reg_sfd_uc_tunnel_pack6()`.
- `SFN` defines FDB notification polling and unpacking for learned/aged MAC and tunnel entries.

State in this area is mostly record-array state. `SFD` and `SFN` use fixed base lengths, record lengths, and max record counts. `mlxsw_reg_sfd_rec_pack()` updates `num_rec` when a record index extends the current count.

### VLAN, Bridge, Flooding, and LAG Registers

The chunk defines per-port VLAN and bridge controls:

- `SPMS`, `SPVID`, `SPVM`, `SPAFT`, `SPVTR`, `SVPE`, `SPVMLR`, `SPFSR`, `SPVC`, `SPEVET` cover STP state, PVID, VLAN membership, acceptable frame types, stacking, virtual-port enablement, per-{port,VID} learning, FDB security, VLAN classification, and egress VLAN EtherType.
- `SFGC`, `SFDF`, `SFMR`, `SFFP`, `SMPE`, and `SMID2` cover flooding table selection, FDB flushing, FID management, FID flooding profiles, multicast egress VID mapping, and multicast ID membership.
- `SLDR`, `SLCR`, and `SLCOR` cover LAG descriptor operations, hash configuration, and collector membership.
- `SVFA` maps VID, `{port,VID}`, or VNI to FID and can bind ingress RIF metadata.

Control flow here is mostly "pack one operation" helpers. Some helpers pack record ranges, for example `mlxsw_reg_spvm_pack()` and `mlxsw_reg_spvmlr_pack()` iterate over VID ranges and populate indexed records. `mlxsw_reg_spvmlr_pack()` emits `WARN_ON()` if the record count is outside 1..255; `mlxsw_reg_spvm_pack()` does not emit the same explicit bound check.

### Congestion and QoS Registers

QoS and congestion-related registers in this chunk include:

- `CWTP` and `CWTPM` configure WRED/ECN profiles and traffic-class profile mappings.
- `QPTS`, `QPCR`, `QTCT`, `QEEC`, `QRWE`, `QPDSM`, `QPDP`, `QPDPM`, `QTCTM`, and `QPSC` cover trust state, policers, priority-to-traffic-class mapping, ETS elements and shapers, rewrite enablement, priority/DSCP mappings, multicast-aware TC selection, and PTP shaper settings.

The helpers set sane baseline defaults such as single-rate discard policers, all traffic colors mapped to the same DSCP, all PFC priorities updated, or bytes-mode shaper limits. Several constants encode hardware ranges for CIR/CBS and shaper burst-size validation, but the pack helpers generally assume callers validate those constraints.

### Policy Engine and ACL Registers

The policy engine area defines ACL binding, allocation, TCAM entries, eRP, and bloom-filter support:

- `PGCR`, `PPBT`, `PACL`, `PAGT`, `PTAR`, `PPRR`, `PPBS`, `PRCR`, `PEFA`, `PEMRBT`.
- `PTCE2` and `PTCE3` describe TCAM entry programming for Spectrum and A-TCAM capable hardware.
- `PERPT`, `PERAR`, `PERCR`, `PERERP`, and `PEABFE` describe eRP tables, region association/configuration, region eRP pointers, and algorithmic bloom filter entries.
- `IEDR` deletes infrastructure entries in KVD/resource tables.

State in this area includes opaque TCAM region-info blobs, flexible key/action buffers, eRP vectors, bloom-filter record arrays, and KVD indices. Helpers such as `mlxsw_reg_pagt_acl_id_pack()`, `mlxsw_reg_peabfe_rec_pack()`, and `mlxsw_reg_iedr_rec_pack()` auto-grow record counts based on `rec_index`.

Dependencies are visible on Spectrum ACL and KVD code: TCAM helpers are consumed by `spectrum_acl_*`, bloom-filter helpers by `spectrum_acl_bloom_filter.c`, and `IEDR` by Spectrum-2 KVDL deletion paths.

### Port and Module Registers

The port-management section defines:

- `PMLP`, `PMTU`, `PTYS`, `PPAD`, `PAOS`, `PFCC`, `PPCNT`, `PPTB`, `PBMC`, `PSPA`, `PMAOS`, `PPLR`, `PMTDB`, `PMECR`, `PMPE`, `PDDR`, `PMMP`, `PLLP`, and `PMTM`.

These cover module/lane to local-port mapping, MTU, speed capabilities/admin/oper state, per-port MAC addresses, admin/oper status, pause/PFC policy, performance counters, priority-to-buffer mapping, port buffer allocation, switch-partition allocation, module admin status, loopback, module mapping database, mapping events, module plug/unplug events, diagnostics, module memory-map override, label-port mapping, and module type.

`PTYS` exposes both legacy and extended Ethernet speed bitmasks and separate pack/unpack helpers. `PPCNT` defines many 64-bit counter accessors grouped by IEEE, RFC, discard, priority, traffic class, and congestion groups. `PMAOS`, `PMPE`, and related module registers depend on slot/module index conventions used by environment and line-card code.

### Host Trap Registers

`HTGT` and `HPKT` define CPU trap group and trap ID programming:

- `HTGT` maps trap groups to local CPU path, optional policer, mirror behavior, priority, traffic class, and RDQ.
- `HPKT` maps trap IDs to actions and trap groups, with optional control-buffer use.

The `mlxsw_reg_htgt_pack()` helper disables the policer when the ID is `MLXSW_REG_HTGT_INVALID_POLICER`; otherwise it enables the policer and sets `pid`. `mlxsw_reg_hpkt_pack()` chooses control-buffer policy based on `is_ctrl`.

These APIs are consumed by core trap setup and listener programming in `core.c`.

### Router, Tunnel, and LPM Registers

The router section defines:

- `RGCR` for global IPv4/IPv6 router enablement and router feature bits.
- `RITR` for router interface create/delete/configuration, including VLAN, FID, sub-port, and loopback/IPIP RIF variants.
- `RTAR`, `RRCR` for multicast-router TCAM region allocation/copy.
- `RATR`, `RATRAD` for adjacency entries, counters, and activity dumps.
- `RDPM` for routed DSCP-to-priority mapping.
- `RICNT` for router interface counters.
- `RALTA`, `RALST`, `RALTB`, `RALUE`, `RAUHT`, `RALEU`, `RAUHTD` for algorithmic LPM tree allocation, tree structure, VR/protocol binding, route entries, host entries, ECMP action updates, and host-table dumps.
- `RTDP` and `RIPS` for tunnel decapsulation properties and stored IPv6 addresses.
- `RIGR2` begins at the end of this chunk and defines initial multicast egress interface list fields.

Router helpers compose base packers with action-specific packers. For example, `mlxsw_reg_ralue_pack4()`/`pack6()` set route keys, then `mlxsw_reg_ralue_act_remote_pack()`, `act_local_pack()`, or `act_ip2me_*()` fill action fields. `RITR` similarly uses base RIF packing plus type-specific add-ons for VLAN, sub-port, and IPIP loopback.

## Control Flow and Data Flow

The dominant flow is:

1. Caller allocates a payload buffer sized by `MLXSW_REG_LEN(name)` or an equivalent constant.
2. Caller invokes a `mlxsw_reg_*_pack()` helper, which usually calls `MLXSW_REG_ZERO()`.
3. The helper sets index/op fields and the specific RW fields for the desired operation.
4. Caller submits the payload through the register access layer outside this header.
5. For query responses, caller reads fields through generated `get` accessors or helper-specific unpack functions.

For indexed record registers, helpers maintain `num_rec` or `size` fields when adding records. No dynamic allocation happens in this header; all record arrays have compile-time maximum counts and fixed record strides. Opaque binary regions, keys, masks, and action sets are copied with generated buffer accessors.

## State and Invariants

Important state encoded by this chunk includes:

- Register identity and payload length for every defined register.
- Switch partition IDs, local ports, system ports, LAG IDs, FIDs, VIDs, MIDs, RIF IDs, virtual router IDs, trap IDs, trap groups, KVD indices, TCAM region IDs, eRP banks/indices, and counter indices.
- Activity bits for FDB, ACL, route, host, and adjacency entries, with clear-on-read or explicit clear operations.
- Record counts for bulk registers: `SFD`, `SFN`, `SPVM`, `SPVMLR`, `PAGT`, `PEABFE`, `IEDR`, `RAUHTD`, and related arrays.
- Hardware feature mode assumptions, including legacy vs unified bridge model, Spectrum generation differences, CFF vs non-CFF flooding, NVE/IPIP tunnel support, and CPU-port exceptions.

Several helpers encode fixed defaults: `swid` is often zero, sub-port is often zero, VLAN/FID learning defaults are explicit, `RITR` enables IPv4/IPv6 and multicast forwarding by default, and host traps default to local CPU paths.

## Dependencies

Direct includes:

- `<linux/kernel.h>` for `WARN_ON`, `DIV_ROUND_UP`, and kernel helpers.
- `<linux/string.h>` for `memset()` and `memcpy()` paths.
- `<linux/bitops.h>` for `BIT()` and bit iteration.
- `<linux/if_vlan.h>` for VLAN constants used by related port logic.
- `item.h` for all generated field accessors and endian-aware payload manipulation.
- `port.h` for `enum mlxsw_port_admin_status` and port constants used by `PAOS`.

Visible downstream users include:

- `core.c` for trap group and packet trap programming.
- `spectrum_switchdev.c` for FDB, FDB notification, VLAN, and FDB flush operations.
- `spectrum_fid.c` and `spectrum_pgt.c` for FID, flooding, SMPE, and SMID programming.
- `spectrum_acl_*` for TCAM, A-TCAM, eRP, bloom-filter, and action-set programming.
- `spectrum_router.c`, `spectrum1_mr_tcam.c`, and `spectrum_mr_tcam.c` for router, route, adjacency, multicast, RIF, and tunnel programming.
- `core_env.c`, `core_linecards.c`, `core_hwmon.c`, and `core_thermal.c` for module, line-card, sensor, and environment registers beyond or around this chunk.

## Risks and Edge Cases

- `mlxsw_reg_slcor_col_disable_pack()` sets `MLXSW_REG_SLCOR_COL_LAG_COLLECTOR_ENABLED`, the same value as the enable helper. Based on the enum and helper name, this appears suspicious and may be a bug unless callers intentionally avoid this helper or the hardware treats the value differently elsewhere.
- Many pack helpers trust callers to pass field values within documented hardware ranges. Overlarge record indexes, VLAN ranges, ECMP sizes, TCAM sizes, rate values, and bit-vector sizes can silently truncate through bitfield setters or overrun semantic limits even if the payload memory remains within the fixed register buffer.
- Record-count auto-growth helpers only compare `rec_index` against the current count; they generally do not guard against max record counts. `SPVMLR` has an explicit `WARN_ON()`, but similar range packers such as `SPVM` do not.
- Several operation enums overload the same numeric values for query and write operations. Correctness depends on the register access method selecting the proper interpretation.
- Activity clear operations have side effects by design. Query helpers using clear-on-read or dump-and-clear can alter device state while reading.
- Some helpers set reserved or generation-specific fields unconditionally to zero or a provided value. Correct behavior depends on higher-level code checking hardware capabilities and bridge/flooding/tunnel modes.
- `RDPM` uses a negative indexed step from the last byte of the register. This is intentional but unusual; any change to the register length or entry count must preserve the reverse indexing calculation.
- Buffer-copy helpers assume non-NULL source pointers except where explicitly checked, such as `mlxsw_reg_pefa_pack()` for the optional action-set pointer.

## Unresolved Cross-Chunk References

- `RIGR2` begins at lines 8801-8859 but is not complete in this chunk. The remaining ERIF fields and likely `mlxsw_reg_rigr2_pack()` / `mlxsw_reg_rigr2_erif_entry_pack()` helpers are outside the requested range.
- Later register definitions after line 8859 are not covered, including additional router multicast, resource, management, tunnel, and shared-buffer registers referenced by downstream code.
- `mlxsw_reg_id_str()` and event register definitions near the end of `reg.h` are outside this chunk, so this report does not cover the final register ID string mapping or event payload helpers.
- Hardware capability constants referenced in comments, such as `cap_max_*`, `CONFIG_PROFILE.*`, CFF flood mode, and Spectrum-generation support, are not defined here and must be resolved through device capability discovery and profile code in other chunks.
