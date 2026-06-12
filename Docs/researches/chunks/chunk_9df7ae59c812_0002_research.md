# Chunk Research: chunk_9df7ae59c812_0002

Source: `sources/linux/drivers/net/ethernet/sfc/mcdi_pcol.h`, lines 5382-10731.

## Scope

This chunk is a generated MCDI protocol definition region for Solarflare/Xilinx SFC networking firmware. It defines wire-format constants only: command IDs, privilege categories, request/response lengths, field offsets, bit positions, enum values, and variable-length array helpers. There is no executable C control flow in this slice, but the layout macros are consumed by driver code that builds and parses MCDI messages.

Major areas covered:

- Ethernet technology, link status, pause, FEC/autoneg, loopback, flow-control, link-control, and link-state protocol definitions.
- Legacy and newer link/MAC configuration and statistics commands.
- Wake-on-LAN, PHY/media, sensor, dynamic sensor, workaround, reboot, and NVRAM command layouts.
- Newer network-port handle APIs for port enumeration, port-scoped MAC/link/module operations, port events, and port statistics.
- Legacy and newer NVRAM partition type enumerations, ending mid-enum at `NVRAM_PARTITION_TYPE_BUNDLE_LOG`.

## APIs And Data Definitions

### Link and PHY protocol structures

- `MC_CMD_ETH_TECH` continues from the previous chunk and defines Ethernet technology bit indices through high-speed 100G/200G/400G modes, `MC_CMD_ETH_TECH_AUTO`, `MC_CMD_ETH_TECH_25GBASE_LR_ER`, `MC_CMD_ETH_TECH_100GBASE_CR10`, and `MC_CMD_ETH_TECH_NONE`. The field is a 128-bit bitshift domain, used by auto-negotiation and port capability masks.
- `MC_CMD_LINK_STATUS_FLAGS` is a 64-bit status flag structure for link diagnostics. Flags cover overall link up, PHY/module absence or faults, PMD/PMA/PCS/FEC health, autonegotiation failures, and link-training failures.
- `MC_CMD_PAUSE_MODE`, `MC_CMD_ETH_AN_FIELDS`, `MC_CMD_LOOPBACK_V2`, `MC_CMD_FCNTL`, and `MC_CMD_LINK_FLAGS` define reusable structures/enums for pause advertisement, Clause 73 autonegotiation fields, loopback modes, flow control modes, and link control flags.
- `MC_CMD_LINK_CTRL` (`0x6b`, `SRIOV_CTG_LINK`) writes the newer unified port link configuration using a `PORT_HANDLE`. Its request includes control flags, advertised technology and pause masks, requested/forced FEC, forced technology, module-change sequence number, and loopback. It has no response body.
- `MC_CMD_LINK_STATE` (`0x6c`, `SRIOV_CTG_LINK`) reads the newer unified link state by `PORT_HANDLE`. Response versions report status flags, configured technology/FEC/pause/loopback, advertised/link-partner/supported abilities, control flags, link and module sequence numbers, local AN support, and in V3 explicit speed and full-duplex status.
- Legacy `MC_CMD_GET_LINK` (`0x29`) and `MC_CMD_SET_LINK` (`0x2a`) remain defined. V2/V3 variants add MAE link endpoint selectors and module-change sequence handling. Their fields use older capability bitmasks from `MC_CMD_GET_PHY_CFG_OUT/SUPPORTED_CAP`, not the newer 128-bit `MC_CMD_ETH_TECH` ability shape.
- `MC_CMD_SET_ID_LED` (`0x2b`) defines LED state values `OFF`, `ON`, and `DEFAULT`.
- `MC_CMD_GET_PHY_STATE` (`0x43`) reports `OK` or `ZOMBIE`; V2 allows a `MAE_LINK_ENDPOINT_SELECTOR` target.
- `MC_CMD_GET_PHY_MEDIA_INFO` (`0x4b`) reads decoded media pages, including DSFP bank/page packing and a V2 target selector.

### MAC configuration and statistics

- `MC_CMD_SET_MAC` (`0x2c`) defines legacy MAC configuration request variants. Fields include MTU, drain, MAC address, reject-unicast/broadcast flags, flow control, include-FCS flag, and in extended/V3 forms a control mask and MAE target selector. `MC_CMD_SET_MAC_V2_OUT` returns the configured MTU.
- `MC_CMD_MAC_FLAGS`, `MC_CMD_TRANSMISSION_MODE`, and `MC_CMD_MAC_CONFIG_OPTIONS` define reusable newer MAC-control domains.
- `MC_CMD_MAC_CTRL` (`0x1df`, `SRIOV_CTG_LINK`) is the newer port-handle MAC configuration API. It applies only selected fields indicated by `CONTROL_FLAGS`: address, max frame length, flow control, transmission mode, and include-FCS. V2 adds an 8-bit QBB priority flow-control mask.
- `MC_CMD_MAC_STATE` (`0x1e0`) reads newer MAC state by port handle, echoing configured max frame length, negotiated flow control, MAC address, MAC fault flags, flags, transmission mode, and control flags.
- `MC_CMD_PHY_STATS` (`0x2d`) exposes legacy 32-bit PHY statistics, either via DMA or response payload, indexed by enums from OUI through Clause 22 link-up.
- `MC_CMD_MAC_STATS` (`0x2e`) exposes legacy 64-bit MAC statistics, with DMA/no-DMA request forms and V2 target selector. Statistic indices include generation markers, TX/RX packet/byte/class counters, PM/RXDP counters, vAdapter counters, FEC counters, CTPIO counters, RXDP HLB counters, and link toggles across response versions V1-V5.
- `MC_CMD_STAT_ID` and `MC_CMD_STAT_DESC` define a newer typed statistic identifier/descripter format. The statistic ID encodes a source (`MARKER`, `MAC`, `PHY`) plus per-source stat IDs; descriptors map stat IDs to DMA-buffer indices.
- `MC_CMD_MAC_STATISTICS_DESCRIPTOR` (`0x1e3`) returns a paged descriptor list for a port, including DMA buffer size, entry size, entry count, and `MORE_ENTRIES`.
- `MC_CMD_MAC_STATISTICS` (`0x1e4`) retrieves stats using the descriptor-defined layout, either through DMA or response data.
- `MC_CMD_GET_NETPORT_STATISTICS` (`0x1fa`) is a closely related port-statistics API with similar DMA/periodic flags and a response array of 8-byte counter values. Its periodic interval field is 17 bits starting at bit 15, unlike `MC_CMD_MAC_STATISTICS` where it is 16 bits starting at bit 16.

### Wake-on-LAN, workarounds, and events

- `MC_CMD_WOL_FILTER_SET`, `REMOVE`, `RESET`, and `GET` (`0x32`, `0x33`, `0x34`, `0x45`) define wake filters for magic packet, Windows magic packet, IPv4/IPv6 SYN, bitmap, and link up/down. `SET` returns a filter ID; `REMOVE` and `GET` operate on that ID.
- `MC_CMD_WORKAROUND` (`0x4a`) toggles firmware workarounds by bug number. Bug 26807 may return an extended response indicating whether FLR was performed.
- `EVENT_MASK` plus `MC_CMD_SET_NETPORT_EVENTS_MASK`, `MC_CMD_GET_NETPORT_EVENTS_MASK`, and `MC_CMD_GET_SUPPORTED_NETPORT_EVENTS` (`0x1e9`-`0x1eb`) manage delivery of port link-change and module-change events. Event delivery defaults disabled after start-of-day or control-interface reset.

### NVRAM commands and partition identifiers

- `MC_CMD_NVRAM_TYPES`, `INFO`, `UPDATE_START`, `READ`, `WRITE`, `ERASE`, `UPDATE_FINISH`, `TEST`, `PARTITIONS`, and `METADATA` define the legacy virtual NVRAM APIs.
- NVRAM operations use partition type IDs, offsets, lengths, and variable payloads with MCDI v1/v2 max lengths. Many operations require `PHY_LOCK` for PHY partitions and return `EINVAL`/`EACCES`; update start/finish may return `EPERM` when TSA-bound adapters restrict partition types.
- `MC_CMD_NVRAM_INFO_OUT` and `V2_OUT` expose size, erase size, physical device/address, and flags including protected, TLV, read-only, A/B, write-only, sequential-write, CRC/CMAC-related bits.
- `MC_CMD_NVRAM_READ_IN_V2` adds an A/B read mode: default/current/backup. This supports read-modify-write-verify while holding the update lock.
- `MC_CMD_NVRAM_UPDATE_START_V2_IN` and `FINISH_V2_IN` add verify-result, background, poll, and abort flags. `FINISH_V2_OUT` and `FINISH_V3_OUT` define detailed verification result codes, including secure-image signature, bundle, hash, config, pending, and unknown-type outcomes. V3 adds required action reporting and an 80-byte user-facing error string for bad config.
- `MC_CMD_REBOOT` (`0x3d`) reboots the management controller, optionally after assertion.
- `NVRAM_PARTITION_TYPE` begins near the end of this chunk and maps 16-bit partition IDs for MC/NMC firmware, expansion ROM, static/dynamic/user config, logs, dumps, license, PHY range, FPGA/FC/MUM partitions, UEFI/PXE logs, scratch/spare/manufacturing/status/defaults/FRU/bundle partitions. The enum continues past the chunk boundary.

### Sensors

- `MC_CMD_SENSOR_INFO` (`0x41`) reports supported fixed sensors and threshold ranges. This chunk includes page-aware sensor masks, the next-page bit, many sensor IDs, and `MC_CMD_SENSOR_INFO_ENTRY_TYPEDEF` threshold pairs.
- `MC_CMD_READ_SENSORS` (`0x42`) reads fixed sensor values into a DMA buffer or special response path. EXT variants add a buffer length and an engineering-sensor flag. Sensor value entries contain 16-bit value, 8-bit state, and 8-bit sensor type.
- `MC_CMD_DYNAMIC_SENSORS_LIMITS`, `DESCRIPTION`, and `READING` define Riverhead/SPHINX-backed dynamic sensor structures with handles, names, type/unit, threshold limits, state, and value.
- `MC_CMD_DYNAMIC_SENSORS_LIST`, `GET_DESCRIPTIONS`, and `GET_READINGS` (`0x66`-`0x68`) replace fixed sensor reads on systems with the `DYNAMIC_SENSORS` capability. The list response carries a persistent generation count and sensor handle set; descriptions/readings silently drop stale handles during sensor table changes.

### Newer network-port handle APIs

- `MC_CMD_GET_ASSIGNED_PORT_HANDLE` (`0x1e2`) returns the port handle assigned to the client, or `ENOENT`.
- `NET_PORT_HANDLE_DESC` defines a 53-byte port descriptor with handle, port type (`PHYSICAL`, `VIRTUAL`, `MPORT`), zombie flag, entry source (`PRESENT`, `ADDED`, `DELETED`), and a 40-byte ASCII label.
- `MC_CMD_ENUM_PORTS` (`0x1e5`) returns a clear-on-read list of `NET_PORT_HANDLE_DESC` entries and a `MORE` flag. The response provides `SIZEOF_NET_PORT_HANDLE_DESC` as the entry stride so future firmware can extend the descriptor.
- `MC_CMD_GET_TRANSCEIVER_PROPERTIES` (`0x1e6`) returns interpreted module/fixed-transceiver information: technology ability mask, preferred FEC mask, SFF-8042 code, medium, media subtype, vendor name, part number, serial number, and module-change sequence number.
- `MC_CMD_GET_FIXED_PORT_PROPERTIES` (`0x1e7`) returns fixed MAC/PHY properties excluding inserted modules: current abilities, lane count, loopback masks, MDI cage/lane mapping, and max frame length. V2 adds a 64-bit loopback mask to replace the original 8-bit field.
- `MC_CMD_GET_MODULE_DATA` (`0x1e8`) returns raw module EEPROM data. V2 replaces the awkward unaligned 7-bit `DEVADDR` with an aligned 8-bit `ADDRESSING` container carrying `MODULE_ADDR`.
- `EVB_PORT_ID` defines legacy EVB identifiers for assigned port and MAC0-MAC3.

## Control Flow And State Model

This chunk has declarative protocol layout only. The operational flow is implied by command sequencing:

- Link configuration flow: callers obtain or select a port (`MC_CMD_GET_ASSIGNED_PORT_HANDLE`, `MC_CMD_ENUM_PORTS`, or MAE selector), inspect capabilities/state (`MC_CMD_LINK_STATE`, `MC_CMD_GET_FIXED_PORT_PROPERTIES`, `MC_CMD_GET_TRANSCEIVER_PROPERTIES`), then apply settings through `MC_CMD_LINK_CTRL` or legacy `MC_CMD_SET_LINK`. Module-change sequence fields guard against racing a module swap; `IGNORE_MODULE_SEQ`/ignore bits bypass that protection.
- MAC configuration flow: callers set selected fields using `MC_CMD_MAC_CTRL` or legacy `MC_CMD_SET_MAC`, then read back `MC_CMD_MAC_STATE` or legacy `MC_CMD_GET_LINK` for negotiated flow control and fault state.
- Statistics flow: legacy paths use fixed stat enum indices and optional generation markers; newer paths first query `MC_CMD_MAC_STATISTICS_DESCRIPTOR`, size and zero a DMA buffer, then request `MC_CMD_MAC_STATISTICS`/`MC_CMD_GET_NETPORT_STATISTICS`. Generation start/end markers must be compared when copying DMA data.
- NVRAM update flow: discover partition types/info, call `NVRAM_UPDATE_START`, then `READ`/`ERASE`/`WRITE`, then `NVRAM_UPDATE_FINISH`. V2/V3 finish can run verification in the background and report pending/success/failure result codes. A/B partition reads can select current or backup targets while the write lock is held.
- Sensor flow: fixed sensors use `SENSOR_INFO` to enumerate thresholds and `READ_SENSORS` for values. Dynamic sensors use `DYNAMIC_SENSORS_LIST` to cache handles with a generation count, then fetch descriptions/readings; a dynamic-sensors-change event invalidates cached generation.
- Event flow: port link/module events are opt-in per port using net-port event mask commands, and masks reset to disabled after control-interface resets.

## Dependencies And Cross-References

- Many fields reference definitions outside this chunk:
  - `AN_TYPE` and `FEC_TYPE` are defined just before this chunk.
  - Older link capability bit definitions come from `MC_CMD_GET_PHY_CFG_OUT/SUPPORTED_CAP` in earlier lines.
  - `MAE_LINK_ENDPOINT_SELECTOR` and `MAE_MPORT_SELECTOR` are defined later in the file; this chunk embeds their offsets for several V2/V3 target fields.
  - `SRIOV_CTG_*` privilege category constants are defined elsewhere in the header.
  - Event names such as `SENSOREVT`, `CODE_DYNAMIC_SENSORS_CHANGE`, `PORT_LINKCHANGE`, and `PORT_MODULECHANGE` are referenced semantically but their event payload definitions are outside this range.
  - Firmware/board concepts such as SPHINX `sensor_query`, TSA binding, MUM/SUC/NMC, SFF-8472/CMIS, and `mc_flash_layout.h` are external contracts.
- The newer port-handle commands depend on the `PORT_HANDLE` returned by `MC_CMD_GET_ASSIGNED_PORT_HANDLE`/`MC_CMD_ENUM_PORTS`, while older commands often address the implicit assigned port or use `EVB_PORT_ID`/MAE selector forms.
- NVRAM partition type aliases intentionally share values, for example `NVRAM_PARTITION_TYPE_NMC_FIRMWARE` with `MC_FIRMWARE`, `FACTORY_CONFIG` with `STATIC_CONFIG`, `USER_CONFIG` with `DYNAMIC_CONFIG`, and several log/config aliases.

## Risks And Edge Cases

- This file is a protocol ABI. Any change to offsets, lengths, enum values, bit positions, or variable-length formulas can break firmware compatibility.
- Bitmask domains differ: some enums are bit indices (`enum property: bitshift`), some are literal bitmasks, and some are direct values. Mixing these semantics can produce invalid commands.
- Link state fields can be non-intuitive: speed may be non-zero while link is down; configured technology may not equal negotiated outcome; advertised, supported, and link-partner ability blocks use fixed-size substructures.
- Module-change sequence checks are important race protection around hotplug. Ignoring them can apply stale link settings to a newly inserted module.
- Several variable-length payloads expose both MCDI v1 and MCDI2 maxima. Callers must size buffers according to the negotiated transport and validate returned lengths.
- DMA statistics require zero-initialized buffers and generation-marker validation. Copying while firmware updates the buffer can produce inconsistent counters.
- `MC_CMD_WORKAROUND` returning `EINVAL` for unknown workaround IDs is documented as non-fatal; treating it as a hard failure may break older firmware.
- Wake filter structured/simple mode and type-specific payload lengths differ significantly; using the generic 192-byte layout for all cases without respecting type-specific length can expose uninitialized bytes or malformed requests.
- NVRAM update finish can hold firmware-side locks while secure verification runs. Background/poll/pending handling must avoid assuming immediate unlock or success.
- Dynamic sensor handles can become stale during generation changes; description/reading commands may drop invalid handles rather than returning a one-to-one response.
- Newer `NET_PORT_HANDLE_DESC` entries must be walked using the returned stride, not the current compile-time `NET_PORT_HANDLE_DESC_LEN`, because firmware may extend the structure.
- `GET_NETPORT_STATISTICS_IN_PERIOD_MS` has a different bit placement/width from `MAC_STATISTICS_IN_PERIOD_MS`; shared helper code must account for that.

## Unresolved Cross-Chunk References

- The beginning of this chunk is a continuation of `MC_CMD_ETH_TECH`; earlier technology values and the start of the structure are in the previous chunk.
- `AN_TYPE`, `FEC_TYPE`, legacy PHY capability masks, privilege category constants, event payloads, and MAE selector canonical definitions are outside this range.
- `NVRAM_PARTITION_TYPE` continues after line 10731; this chunk ends at `NVRAM_PARTITION_TYPE_BUNDLE_LOG`, so later partition IDs and the end of the structure must be resolved in the next chunk.
- Driver-side users of these macros are not in this file slice. Behavioral validation requires checking callers that compose MCDI buffers, allocate DMA buffers, decode stats, and handle link/module/sensor events.
