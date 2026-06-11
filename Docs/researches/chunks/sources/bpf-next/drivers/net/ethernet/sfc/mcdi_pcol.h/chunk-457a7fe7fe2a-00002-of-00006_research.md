## `sources/bpf-next/drivers/net/ethernet/sfc/mcdi_pcol.h`

This chunk is a protocol-definition header for the Solarflare/Xilinx `sfc` driver’s MCDI control interface. It defines command IDs, privilege categories, request/response payload sizes, field offsets, bit positions, enum values, and variable-length message helpers for link, MAC, PHY, sensor, WoL, NVRAM, module, and network-port management.

Important symbols and layouts visible here include:

- Link control/state:
  - `MC_CMD_LINK_CTRL`, `MC_CMD_LINK_STATE`, legacy `MC_CMD_GET_LINK`, `MC_CMD_SET_LINK`.
  - `MC_CMD_ETH_TECH_*` enumerates Ethernet technologies up to 400G variants, plus `AUTO` and `NONE`.
  - `MC_CMD_LINK_STATUS_FLAGS_*` defines 64-bit diagnostic status bits for link, PMD, PMA, PCS, FEC, autonegotiation, and link training failures.
  - `MC_CMD_ETH_AN_FIELDS` is a fixed-size autonegotiation ability block: 128-bit tech mask, FEC masks, FEC request, pause mask.
  - `MC_CMD_LINK_STATE_OUT`, `_V2`, `_V3` extend link reporting with local AN support, explicit speed, and duplex.

- MAC configuration/statistics:
  - Legacy `MC_CMD_SET_MAC`, newer `MC_CMD_MAC_CTRL`/`MC_CMD_MAC_STATE`, and statistics commands `MC_CMD_MAC_STATS`, `MC_CMD_MAC_STATISTICS_DESCRIPTOR`, `MC_CMD_MAC_STATISTICS`, `MC_CMD_GET_NETPORT_STATISTICS`.
  - `MC_CMD_FCNTL_*` defines flow-control modes, including auto and QBB.
  - `MC_CMD_MAC_FLAGS`, `MC_CMD_TRANSMISSION_MODE`, and `MC_CMD_MAC_CONFIG_OPTIONS` describe modern selective MAC configuration.
  - Statistics are index-based and ABI-sensitive: legacy `MC_CMD_MAC_*` counters, later FEC/CTPIO/RXDP/link-toggle extensions, and newer descriptor-driven `MC_CMD_STAT_ID`/`MC_CMD_STAT_DESC` layouts.
  - DMA statistics use generation start/end markers to detect torn reads.

- PHY, module, and transceiver handling:
  - `MC_CMD_PHY_STATS`, `MC_CMD_GET_PHY_STATE`, `MC_CMD_GET_PHY_MEDIA_INFO`, `MC_CMD_GET_MODULE_DATA`, `MC_CMD_GET_TRANSCEIVER_PROPERTIES`, and `MC_CMD_GET_FIXED_PORT_PROPERTIES`.
  - Module data commands distinguish interpreted transceiver properties from raw EEPROM/module reads.
  - V2 module data adds aligned `MODULE_ADDR`, replacing the older bitfield-only `DEVADDR`.

- Sensors:
  - Legacy static sensor commands: `MC_CMD_SENSOR_INFO`, `MC_CMD_READ_SENSORS`.
  - Dynamic sensor model: `MC_CMD_DYNAMIC_SENSORS_LIST`, `GET_DESCRIPTIONS`, `GET_READINGS`.
  - Dynamic descriptions/readings mirror a `sensor_query SPHINX service` ABI per comments.
  - Sensor pagination uses bit 31 as a next-page flag for extended static sensor masks.

- NVRAM and firmware update:
  - `MC_CMD_NVRAM_TYPES`, `INFO`, `READ`, `WRITE`, `ERASE`, `UPDATE_START`, `UPDATE_FINISH`, `TEST`, `PARTITIONS`, `METADATA`.
  - V2/V3 update finish responses report secure validation result codes, pending background verification, reboot/power-cycle actions, and optional error string.
  - `NVRAM_PARTITION_TYPE_*` defines newer 16-bit partition IDs with aliases for MC/NMC, config partitions, FPGA, MUM/SUC, logs, bundle partitions, etc.; the chunk ends mid-enum.

- Port abstraction:
  - Modern port-handle commands include `MC_CMD_GET_ASSIGNED_PORT_HANDLE`, `MC_CMD_ENUM_PORTS`, port event-mask commands, and netport statistics.
  - `NET_PORT_HANDLE_DESC` encodes handle, type/properties, dynamic source, and a 40-byte ASCII label.
  - Several newer commands take a `PORT_HANDLE`, while older V2/V3 commands embed `MAE_LINK_ENDPOINT_SELECTOR`.

Dependencies and integration role:

- This file is consumed by driver code that builds and parses MCDI wire messages using exact byte offsets and bit positions.
- It depends on other protocol symbols not fully visible here, including `FEC_TYPE`, `AN_TYPE`, `MAE_LINK_ENDPOINT_SELECTOR`, `MC_CMD_GET_PHY_CFG_OUT/SUPPORTED_CAP`, capability bits, and SR-IOV privilege categories such as `SRIOV_CTG_LINK`, `GENERAL`, `ADMIN`, and `ADMIN_TSA_UNBOUND`.
- The header is ABI/binary-tooling critical: every `*_LEN`, `*_OFST`, `*_LBN`, `*_WIDTH`, and variable-length macro is part of the firmware-driver contract.

Risks and sharp edges:

- Many structures are versioned by appending fields; callers must select response variants by returned length and preserve compatibility with older firmware.
- Several masks use enum values as bit indices, not literal bit masks. Misusing `MC_CMD_ETH_TECH_*`, FEC, pause, link flags, or event enum values directly as masks would be wrong unless shifted.
- Variable-length macros have MCDI1 and MCDI2 maxima; buffer sizing must respect the transport in use.
- DMA statistics require zero-initialized buffers and generation-marker validation to avoid inconsistent reads.
- NVRAM update operations have locking, TSA-bound restrictions, background verification, and partition-specific write-size/erase constraints.
- Comments explicitly mark some fields as deprecated, fixed-size, ignored under some capability states, or valid only for specific hardware/firmware families.

Study notes:

- Treat this chunk as a protocol schema, not executable logic.
- For driver changes, start from the command family: legacy link/MAC commands coexist with newer port-handle-based commands.
- When adding support for a field, verify whether it is value enum, bitshift enum, or bitmask enum.
- For stats, prefer descriptor-driven commands where available; legacy fixed indexes are tightly coupled to historical buffer sizes.
- For NVRAM and firmware update paths, preserve the exact start/read-write-erase/finish sequencing and surface V2/V3 verify results rather than collapsing them to generic failure.
