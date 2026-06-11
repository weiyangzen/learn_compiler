## `sources/bpf-next/drivers/net/ethernet/sfc/siena/mcdi_pcol.h`

Partial view of a generated/protocol header defining MCDI command IDs, privilege categories, request/response wire layouts, field offsets, lengths, bit positions, and enum values for Solarflare/Xilinx `sfc/siena` NIC firmware interactions.

Purpose: this chunk is ABI-facing firmware protocol definition. It does not implement behavior; it gives C preprocessor constants used by driver code to build and parse MCDI messages exactly.

Important symbols and configuration:
- RSS context GET flags fields define legacy `_EN` bits and newer per-traffic-class RSS mode nibbles for TCP/UDP/other IPv4/IPv6.
- V-port management: `MC_CMD_VPORT_ADD_MAC_ADDRESS`, `DEL_MAC_ADDRESS`, `GET_MAC_ADDRESSES`, `VPORT_RECONFIGURE`, and `EVB_PORT_QUERY`.
- Device/system operations: `MC_CMD_GET_CLOCK`, `TRIGGER_INTERRUPT`, `SHMBOOT_OP`, `SET_PSU`, `GET_FUNCTION_INFO`, `ENABLE_OFFLINE_BIST`, `READ_FUSES`, `FUSE_DIAGS`.
- Licensing: legacy `MC_CMD_LICENSING`, V3 licensing commands, app/feature state queries, validation, masking, and temporary license installation/status.
- Parser/dispatcher and encapsulation: `SET/GET_PARSER_DISP_CONFIG`, `SET_TUNNEL_ENCAP_UDP_PORTS`, `VNIC_ENCAP_RULE_ADD/REMOVE`.
- Port and privilege control: `GET_PORT_MODES`, `OVERRIDE_PORT_MODE`, `GET_WORKAROUNDS`, `PRIVILEGE_MASK`, `PRIVILEGE_MODIFY`, `LINK_STATE_MODE`.
- Shared structure definitions: `TUNNEL_ENCAP_UDP_PORT_ENTRY`, `FUNCTION_PERSONALITY`, and `PCIE_FUNCTION`.

Dependencies and integration role:
- Depends on previously defined privilege category macros such as `SRIOV_CTG_GENERAL`, `SRIOV_CTG_ADMIN`, and `SRIOV_CTG_INSECURE`.
- Many comments reference other protocol definitions not visible in this chunk, such as `MC_CMD_VPORT_ALLOC`, `MC_CMD_WORKAROUND`, `TLV_PORT_MODE_*`, `LICENSED_*`, `MAE_MPORT_SELECTOR_ASSIGNED`, and `MAE_MCDI_ENCAP_TYPE`.
- Driver code using this header must use these constants for byte offsets, little wire-field widths, variable-length message sizing macros, and MCDI/MCDI2 maximum payload differences.

Risks:
- ABI fragility is high: changing any numeric command ID, offset, length, bit number, or enum value would break firmware-driver compatibility.
- Several commands are privileged or dangerous: PSU adjustment is explicitly warranty-voiding; offline BIST tears down queues and requires reboot; tunnel UDP port updates may reset all functions; insecure commands are restricted on secure adapters.
- Variable-length response macros require careful bounds handling, especially where MCDI and MCDI2 max sizes differ.
- Some comments document compatibility traps, notably RSS legacy `_EN` vs `_MODE` behavior and workaround reporting for older firmware.

Study notes:
- Treat this file as generated protocol source, not normal hand-written logic.
- The naming convention is systematic: `MC_CMD_<CMD>_{IN,OUT}_<FIELD>_{OFST,LEN,LBN,WIDTH}`.
- `_OFST` is byte offset, `_LEN` is byte length, `_LBN` is bit position, `_WIDTH` is bit width.
- `_LEN(num)` and `_<ARRAY>_NUM(len)` macros describe variable-size payload packing.
- Privilege category macros after each command are part of the command authorization model and are as important as the layout constants.
