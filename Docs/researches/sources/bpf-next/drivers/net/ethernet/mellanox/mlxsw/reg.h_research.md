# Research: sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/reg.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/reg.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/reg.h/chunk-9762477e0d01-00001-of-00002_research.md` |
| 2 | 262144-388489 | `Docs/researches/chunks/sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/reg.h/chunk-9762477e0d01-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-9762477e0d01-00001-of-00002`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/reg.h`

**Purpose:**  
Partial view of a large Mellanox `mlxsw` Linux kernel register ABI header. It defines register metadata, bitfield accessors, enums, constants, and inline pack/unpack helpers for building `char *payload` buffers sent to switch firmware/hardware registers.

**Core symbols and patterns:**
- `struct mlxsw_reg_info`: register ID, byte length, and symbolic name.
- `MLXSW_REG_DEFINE`, `MLXSW_REG`, `MLXSW_REG_LEN`, `MLXSW_REG_ZERO`: register declaration and payload setup helpers.
- Heavy use of `MLXSW_ITEM32`, `MLXSW_ITEM64`, `MLXSW_ITEM_BUF`, `MLXSW_ITEM*_INDEXED`, and `MLXSW_ITEM_BIT_ARRAY` from `item.h` to generate field get/set/memcpy helpers.
- Pack helpers generally zero the payload, set index/op fields, then set register-specific RW fields.

**Register areas visible in this chunk:**
- Switch/L2: `SGCR`, `SPAD`, `SSPR`, `SFDAT`, `SFD`, `SFN`, `SPMS`, `SPVID`, `SPVM`, `SPAFT`, `SFGC`, `SFDF`, `SLDR`, `SLCR`, `SLCOR`, `SPMLR`, `SVFA`, `SPVTR`, `SVPE`, `SFMR`, `SPVMLR`, `SPFSR`, `SPVC`, `SFFP`, `SPEVET`, `SMPE`, `SMID2`.
- Policy/ACL/TCAM: `PGCR`, `PPBT`, `PACL`, `PAGT`, `PTAR`, `PPRR`, `PPBS`, `PRCR`, `PEFA`, `PEMRBT`, `PTCE2`, `PERPT`, `PERAR`, `PTCE3`, `PERCR`, `PERERP`, `PEABFE`, `IEDR`.
- QoS/congestion: `QPTS`, `QPCR`, `QTCT`, `QEEC`, `QRWE`, `QPDSM`, `QPDP`, `QPDPM`, `QTCTM`, `QPSC`, `CWTP`, `CWTPM`.
- Port/module management: `PMLP`, `PMTU`, `PTYS`, `PPAD`, `PAOS`, `PFCC`, `PPCNT`, `PPTB`, `PBMC`, `PSPA`, `PMAOS`, `PPLR`, `PMTDB`, `PMECR`, `PMPE`, `PDDR`, `PMMP`, `PLLP`, `PMTM`.
- Host traps: `HTGT`, `HPKT`.
- Router/tunnel/LPM: `RGCR`, `RITR`, `RTAR`, `RATR`, `RDPM`, `RICNT`, `RRCR`, `RALTA`, `RALST`, `RALTB`, `RALUE`, `RAUHT`, `RALEU`, `RAUHTD`, `RTDP`, `RIPS`, `RATRAD`, and the beginning of `RIGR2`.

**Dependencies:**
- Linux headers: `kernel.h`, `string.h`, `bitops.h`, `if_vlan.h`.
- Local headers: `item.h` for register field accessor macro generation, `port.h` for local-port related symbols such as `MLXSW_ITEM32_LP` and `enum mlxsw_port_admin_status`.
- Uses kernel helpers/macros such as `BIT`, `WARN_ON`, `DIV_ROUND_UP`, `for_each_set_bit`, `memset`, and IPv6 address type `struct in6_addr`.

**Integration role:**
- This header is an ABI map between driver logic and device firmware register layouts.
- Higher-level switch, router, QoS, trap, ACL, port, and tunnel code can call pack helpers like `mlxsw_reg_sfd_uc_pack()`, `mlxsw_reg_ptys_eth_pack()`, `mlxsw_reg_ralue_pack4()`, etc., then submit the resulting payload through the mlxsw register access path elsewhere.
- Unpack helpers expose selected response fields, especially notifications, counters, port labels, TCAM info, and route/host dump entries.

**Risks and sharp edges visible here:**
- Layout correctness is critical: IDs, lengths, offsets, widths, and indexed strides must exactly match firmware ABI.
- Several helpers grow `num_rec` from `rec_index` but do not bounds-check against `*_REC_MAX_COUNT`; callers must enforce limits.
- Some range checks exist only in comments. Example: `mlxsw_reg_spvmlr_pack()` warns on invalid record count, while similar bulk helpers rely on caller discipline.
- `mlxsw_reg_slcor_col_disable_pack()` sets `MLXSW_REG_SLCOR_COL_LAG_COLLECTOR_ENABLED`; by name and enum, this appears inconsistent and should be checked against the rest of the repo/history.
- Many fields are reserved or generation-specific for SwitchX, Spectrum, Spectrum-2, etc.; callers must gate use by device capability.
- Query/write enum values intentionally overlap in several registers, so operation context matters.
- This is a partial chunk and ends mid-`RIGR2`; later fields and helpers are unavailable here.

**Study notes:**
- Start by understanding `item.h`; most behavior is macro-generated field access into raw register payloads.
- Treat each `*_pack()` helper as documenting the driver's default policy for that hardware operation.
- Pay attention to comments marked `Access: Index`, `RW`, `RO`, `WO`, and `OP`; they indicate how payload fields are meaningful for get/set operations.
- For compiler or ABI learning, this file is a dense example of declarative binary layout construction in C using macros plus small inline builders.

### Chunk 2: `chunk-9762477e0d01-00002-of-00002`

## `sources/bpf-next/drivers/net/ethernet/mellanox/mlxsw/reg.h`

This chunk defines many Mellanox `mlxsw` hardware register layouts and inline pack/unpack helpers. The file is a register ABI description layer: each `MLXSW_REG_DEFINE()` declares a register ID/length, while `MLXSW_ITEM32`, `MLXSW_ITEM64`, `MLXSW_ITEM_BUF`, `MLXSW_ITEM_BIT_ARRAY`, and indexed variants define typed accessors over raw register payload buffers.

Important register groups visible here:

- Router registers: `rigr2`, `recr2`, `rmft2`, `reiv`
  - Configure router interface groups, ECMP hashing, multicast forwarding table entries, and eRIF/egress-port to VID mapping.
  - `mlxsw_reg_recr2_pack()` initializes ECMP hash seed and symmetric hashing.
  - `rmft2` supports IPv4/IPv6 multicast entries with masks and flexible ACL action sets.

- Management/fan/thermal/cable registers: `mfcr`, `mfsc`, `mfsm`, `mfsl`, `fore`, `mtcap`, `mtmp`, `mtwe`, `mtbr`, `mcia`, `mcion`
  - Cover PWM fan control, fan speed readings/limits/events, temperature sensors, bulk temperature reads, module EEPROM access, and module IO status.
  - `MLXSW_REG_MTMP_TEMP_TO_MC()` converts signed 0.125 C units into millidegrees Celsius.
  - `mcia` includes SFP/QSFP EEPROM constants, page handling, I2C addresses, module IDs, and status codes.

- Monitoring/mirroring/PTP registers: `mpat`, `mpar`, `mpsc`, `mgpc`, `mprs`, `mogcr`, `mpagr`, `momte`, `mtpppc`, `mtpptr`, `mtptpt`, `mtpcpc`
  - Configure port analyzer sessions, SPAN/RSPAN/ERSPAN details, packet sampling, general-purpose counters, parser depth, mirroring triggers, and PTP timestamping/traps/correction.
  - `mpat` has helpers for local Ethernet, remote VLAN, and L3 IPv4/IPv6 mirroring encapsulation.
  - `mtpptr` unpacks timestamp FIFO records by combining high/low 32-bit timestamp words.

- Firmware/update/debug/downstream-device registers: `mgir`, `mrsr`, `mlcr`, `mtpps`, `mtutc`, `mcqi`, `mcc`, `mcda`, `mcam`, `mfgd`, `mgpir`, `mbct`, `mddt`, `mddq`, `mddc`, `mfde`
  - Query hardware/firmware info, reset commands, LEDs, PPS/UTC time controls, firmware component update capabilities/FSM/data transfer, management feature masks, firmware fatal debug, peripheral info, binary code transfer, downstream device tunneling/query/control, and firmware debug events.
  - `mcqi`/`mcc`/`mcda` form a firmware component update path: query component capabilities, drive update FSM, transfer component data.
  - `mbct` transfers binary code chunks up to `MLXSW_REG_MBCT_DATA_LEN` / 1024 bytes.
  - `mddt` tunnels an inner register payload to a downstream device and returns an `inner_payload` pointer.

- Tunneling registers: `tngcr`, `tnumt`, `tnqcr`, `tnqdr`, `tneem`, `tndem`, `tnpc`, `tigcr`, `tieem`, `tidem`
  - Configure NVE/VXLAN-like tunnels, underlay multicast entries, tunnel QoS/DSCP, ECN encapsulation/decapsulation mappings, tunnel port learning, and IP-in-IP TTL/ECN behavior.
  - `tngcr` sets defaults for NVE TTL, flow label behavior, UDP source-port hashing, and multicast/flood group sizes.

- Shared buffer registers: `sbpr`, `sbcm`, `sbpm`, `sbmm`, `sbsr`, `sbib`
  - Configure shared buffer pools, port priority-group/traffic-class quotas, port-pool quotas, multicast buffer quotas, status/occupancy reads, and internal buffers.
  - Shared enums and constants define ingress/egress direction and dynamic threshold limits.

The chunk ends with `mlxsw_reg_infos[]`, a registry of all known register descriptors visible across the full header, and `mlxsw_reg_id_str()`, which maps a numeric register ID to its name by linear search. It also defines the `PUDE` port up/down event layout, including switch ID, local port, admin status, and operational status.

Dependencies are macro-heavy and external to this chunk: register metadata/accessor generation depends on `MLXSW_REG_DEFINE`, `MLXSW_REG`, `MLXSW_REG_ZERO`, `MLXSW_ITEM*`, `BIT`, `GENMASK`, `ARRAY_SIZE`, `WARN_ON`, `WARN_ON_ONCE`, `struct in6_addr`, `struct mlxsw_reg_info`, and enums such as `mlxsw_reg_tunnel_port` and `mlxsw_reg_flow_counter_set_type`. The helpers operate on caller-provided `char *payload` buffers sized according to each register’s declared length.

Integration role: this header is the low-level contract between driver logic and Mellanox firmware/hardware register access. Higher layers should call the pack helpers before issuing register writes/queries and unpack helpers after responses/events. The `mlxsw_reg_infos[]` table likely supports validation, name lookup, or register dispatch by exposing IDs, names, and lengths in one list.

Risks and sharp edges:

- Many helpers assume non-null output pointers; some check optional outputs, others dereference directly.
- `mlxsw_reg_mcda_pack()` casts `u8 *` data to `u32 *`, which is ABI-sensitive for alignment and endianness expectations.
- Register field widths are narrow and often hardware-capped; callers must respect ranges such as sampling rates, buffer sizes, port pages, EEPROM read sizes, and component transfer sizes.
- Several comments mark fields as reserved on specific ASIC generations; visible helpers generally do not enforce those generation constraints.
- `mddt` truncates oversized inner payload length after `WARN_ON`, so callers must ensure downstream register payloads fit.
- `mlxsw_reg_id_str()` is a linear lookup over a large static table, acceptable for diagnostics but not ideal for hot paths.

Study notes: read this file as an ABI map, not business logic. The key pattern is “zero payload, set index/op/config fields, optionally copy buffers.” Pay close attention to access annotations (`Index`, `RW`, `RO`, `WO`, `OP`) because they indicate whether a field should be set before a query/write or only read from responses/events.
