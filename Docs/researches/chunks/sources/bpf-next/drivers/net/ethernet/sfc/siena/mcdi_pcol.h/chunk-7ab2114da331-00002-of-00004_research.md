## `sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi_pcol.h`

Partial protocol-definition header for Solarflare/SFC Siena MCDI firmware commands. This chunk is macro-only ABI surface: command IDs, request/response lengths, field offsets, bit positions, enum values, variable-length array sizing macros, and SR-IOV privilege categories. It starts mid-`MC_CMD_REBOOT_MODE` and ends mid-`MC_CMD_GET_CAPABILITIES_V2`.

Important command groups visible:

- Sensor APIs: `MC_CMD_SENSOR_INFO`, `MC_CMD_READ_SENSORS`, `MC_CMD_SENSOR_SET_LIMS`, plus newer dynamic sensor commands `MC_CMD_DYNAMIC_SENSORS_LIST`, `GET_DESCRIPTIONS`, and `GET_READINGS`. These define fixed legacy sensor IDs, paged sensor masks, engineering flags, DMA/response modes, state enums, and dynamic handle-based sensor records.
- PHY/media/NVRAM/admin: `GET_PHY_STATE`, `GET_PHY_MEDIA_INFO`, `NVRAM_TEST`, `NVRAM_PARTITIONS`, `NVRAM_METADATA`, `GET_MAC_ADDRESSES`, `CLP`, and many NVRAM partition type IDs.
- MUM/QSFP support: `MC_CMD_MUM` multiplexes operations for versioning, raw I2C, register read/write, GPIO, sensors, clocks, FPGA load, QSFP operations, and DDR info. The request layouts heavily reuse header/opcode fields.
- Queue and datapath setup: `INIT_EVQ`, `INIT_RXQ` through V5, `INIT_TXQ`, corresponding `FINI_*`, VI allocation/query/dump, buffer table and PIO buffer allocation. These are DMA and ABI critical: queue init messages carry 4K-aligned host page addresses, queue indices, timer modes, packet prefix IDs, packed stream/equal-stride modes, QDMA buffer sizes, and checksum/timestamp/CTPIO flags.
- Filtering/parser dispatch: `MC_CMD_FILTER_OP` base, extended, and V3 layouts define match fields for L2/L3/L4, VLAN, unknown unicast/multicast, encapsulated VXLAN/Geneve/NVGRE inner-frame matches, RSS/.1p delivery, and DPDK-specific mark/flag actions. `GET_PARSER_DISP_INFO` reports supported match sets and restrictions.
- Capability and licensing structs: `GET_CAPABILITIES` and partially visible `GET_CAPABILITIES_V2` expose feature bits, RX/TX datapath firmware IDs, parser firmware versions, hardware/license capability words. `LICENSED_*` structs define application and firmware feature bitmasks.

Dependencies are mostly symbolic constants referenced from elsewhere in the same protocol family: `SRIOV_CTG_GENERAL`, `SRIOV_CTG_ADMIN`, `SRIOV_CTG_LINK`, `SRIOV_CTG_ONLOAD`, `SRIOV_CTG_INSECURE`, and command references such as `MC_CMD_NVRAM_TYPES`, `MC_CMD_GET_WORKAROUND`, `MC_CMD_RSS_CONTEXT_ALLOC`, `MC_CMD_DOT1P_MAPPING_ALLOC`, and `MC_CMD_GET_RX_PREFIX_ID`. Consumers are expected to pack/unpack byte buffers using these offsets and lengths rather than C structs.

Integration role: this file is the firmware/driver contract. Driver code should use these macros when constructing MCDI requests, validating response lengths, interpreting bitfields, and selecting command variants based on capabilities or firmware support. The many `_LEN(num)` and `_NUM(len)` helpers are central for variable-length MCDI and MCDI2 messages.

Risks and sharp edges:

- Offsets, widths, and lengths are ABI, not implementation details. Any mismatch corrupts firmware commands.
- Several commands have legacy and extended variants with overlapping fields but different total sizes.
- Variable-length arrays have different maxima for MCDI vs MCDI2.
- Some fields are unions or aliases, such as EVQ target vs IRQ number, VNI vs VSID, and CLP MAC variants.
- DMA addresses often require 4K alignment; `READ_SENSORS` can DMA or return inline for the special all-ones address.
- Feature use must be capability-gated: packed stream, equal-stride buffers, DPDK filter actions, dynamic sensors, QDMA buffer sizing, and RX prefix IDs are not universally valid.
- Some operations are disruptive or privileged: `TESTASSERT`, `WORKAROUND`, `SENSOR_SET_LIMS`, `READ_REGS`, MUM operations, SR-IOV configuration, and buffer-table/PIO management.
- Teardown ordering matters: `FINI_EVQ` fails with `EBUSY` if dependent RXQ/TXQ/EVQ users remain.
- The chunk boundary truncates the final `MC_CMD_GET_CAPABILITIES_V2_OUT_RXPD_FW_TYPE_SIENA_COMPAT_PM` define, so the visible text alone should not be treated as a complete header excerpt.

Study notes: read this as a generated protocol map. Track command ID, privilege category, request length, response length, and field byte offset before studying caller code. For queue/filter paths, compare the selected command variant against advertised capabilities. For sensors, distinguish legacy numbered/page-based sensors from dynamic handle-based sensors.
