# Chunk Research: chunk_9c0b27d05c7c_0004

Source path: `sources/linux/drivers/net/ethernet/sfc/siena/mcdi_pcol.h`
Line range: 15709-17204

## Scope

This chunk is the final slice of the generated Solarflare/Xilinx MCDI protocol header. It starts in the tail of the `MC_CMD_RSS_CONTEXT_GET_FLAGS` response field layout and runs through the end of the include guard at `#endif /* MCDI_PCOL_H */`.

The range is preprocessor-only protocol data. It defines command IDs, privilege categories, request and response lengths, byte offsets, bit positions, field widths, array sizing macros, enum constants, and a few shared wire-structure layouts. There are no C functions, inline helpers, declarations with storage, or executable statements in this chunk.

## APIs And Data Defined

- RSS context flag output continuation:
  - Defines the `MC_CMD_RSS_CONTEXT_GET_FLAGS_OUT_FLAGS` field at offset 4 with legacy Toeplitz enable bits for IPv4/TCPv4/IPv6/TCPv6 and newer 4-bit RSS mode fields for TCP/UDP/other IPv4 and IPv6 traffic.
  - The leading comment explains a cross-version compatibility invariant: old enable bits and new mode bits must allow GET results to be reused for SET across old/new driver and firmware combinations.
- V-port and EVB operations:
  - `MC_CMD_VPORT_ADD_MAC_ADDRESS`, `MC_CMD_VPORT_DEL_MAC_ADDRESS`, and `MC_CMD_VPORT_GET_MAC_ADDRESSES` operate on a v-port ID plus 6-byte MAC addresses; GET returns a variable-length MAC array with larger MCDI2 maxima.
  - `MC_CMD_VPORT_RECONFIGURE` replaces VLAN tags and/or MAC addresses using flags, up to two 16-bit VLAN tags packed into one word, four MAC address slots, and an output `RESET_DONE` flag.
  - `MC_CMD_EVB_PORT_QUERY` returns v-port flags and the count of VLAN tags available to a connected v-adaptor.
- Diagnostic, clock, interrupt, boot, fuse, and PSU commands:
  - `MC_CMD_GET_CLOCK` returns system and DPCPU frequencies.
  - `MC_CMD_TRIGGER_INTERRUPT` triggers a function-relative interrupt level.
  - `MC_CMD_SHMBOOT_OP` has an admin-only `PUSH_SLAVE_DATA` operation.
  - `MC_CMD_SET_PSU` is insecure and adjusts PSU voltage rail parameters.
  - `MC_CMD_GET_FUNCTION_INFO` reports PF and VF numbers.
  - `MC_CMD_ENABLE_OFFLINE_BIST` is admin-only and puts the chip into offline BIST until reboot.
  - `MC_CMD_READ_FUSES` reads variable-length OTP fuse data.
  - `MC_CMD_FUSE_DIAGS` returns mismatch, bad-bit, and checksum diagnostics for three fuse areas.
- Licensing APIs:
  - Legacy `MC_CMD_LICENSING`, `MC_CMD_GET_LICENSED_APP_STATE`, and `MC_CMD_LICENSED_APP_OP` support non-V3 licensing state, validation, masking, and key statistics.
  - V3/Medford commands include `MC_CMD_LICENSING_V3`, `MC_CMD_LICENSING_GET_ID_V3`, `MC_CMD_GET_LICENSED_V3_APP_STATE`, `MC_CMD_GET_LICENSED_V3_FEATURE_STATES`, `MC_CMD_LICENSED_V3_VALIDATE_APP`, `MC_CMD_LICENSED_V3_MASK_FEATURES`, and `MC_CMD_LICENSING_V3_TEMPORARY`.
  - V3 data uses 64-bit application/feature masks split into low/high 32-bit offsets, ECDSA validation material, expiration metadata, base/v-adaptor MAC addresses, temporary-license async status, and reserved output regions.
- Parser, port mode, workaround, privilege, and link-state commands:
  - `MC_CMD_SET_PARSER_DISP_CONFIG` and `MC_CMD_GET_PARSER_DISP_CONFIG` set/read parser-dispatcher settings keyed by type and entity.
  - `MC_CMD_GET_PORT_MODES` has base and V2 responses; V2 adds engineering-only port modes distinct from production modes.
  - `MC_CMD_OVERRIDE_PORT_MODE` stores an admin-only warm-reboot port-mode override in MC persistent data until cold reboot.
  - `MC_CMD_GET_WORKAROUNDS` returns implemented and enabled workaround bitmasks for named firmware/hardware bugs.
  - `MC_CMD_PRIVILEGE_MASK` reads or conditionally sets a function privilege mask, using `DO_CHANGE` in the high bit to distinguish read-only from write.
  - `MC_CMD_LINK_STATE_MODE` reads or sets VF link state mode, with `DO_NOT_CHANGE` for read-only queries.
  - `MC_CMD_PRIVILEGE_MODIFY` modifies privilege masks for groups of PCIe functions.
- Tunnel and VNIC encapsulation APIs:
  - `TUNNEL_ENCAP_UDP_PORT_ENTRY` maps a 16-bit UDP port to a 16-bit tunnel protocol, with named VXLAN and Geneve ports/protocols.
  - `MC_CMD_SET_TUNNEL_ENCAP_UDP_PORTS` configures tunnel encapsulation UDP ports and may report that a reset is happening.
  - `MC_CMD_VNIC_ENCAP_RULE_ADD` adds per-VNIC encapsulation detection rules with match flags for ethertype, outer VLAN, destination IP, IP protocol, and destination port; it returns a handle.
  - `MC_CMD_VNIC_ENCAP_RULE_REMOVE` removes a rule by the handle returned by ADD.
- Shared structure definitions:
  - `FUNCTION_PERSONALITY` defines personality IDs including null, EF100, virtio-net, virtio-blk, acceleration management, and acceleration user functions.
  - `PCIE_FUNCTION` defines an 8-byte interface/PF/VF tuple with wildcard and null values for PF and VF fields and host/AP interface IDs.

## Control Flow

There is no runtime control flow in this chunk. The visible control-flow model is the MCDI request/response protocol encoded by macros:

1. Driver code includes this header and allocates an MCDI request buffer sized with an `*_IN_LEN`, `*_IN_LENMIN`, or `*_IN_LEN(num)` macro.
2. The driver writes fields at the specified byte offsets and bit locations, usually through MCDI packing helpers defined outside this chunk.
3. Firmware dispatches by the `MC_CMD_*` command ID and enforces the `MC_CMD_0x*_PRIVILEGE_CTG` category.
4. Driver code interprets the response buffer using `*_OUT_LEN`, `*_OUT_LENMIN`, `*_OUT_LENMAX`, `*_OUT_*_OFST`, and array-count macros.

Several command families imply firmware state transitions or asynchronous control flow even though this header only defines their wire layout:

- `MC_CMD_VPORT_RECONFIGURE` may reset the v-port user before applying VLAN/MAC changes and reports `RESET_DONE`.
- `MC_CMD_ENABLE_OFFLINE_BIST` tears down queues, quiesces the chip, and requires reboot to exit.
- `MC_CMD_LICENSING_V3` report operations can return `EAGAIN` while license processing is in progress.
- `MC_CMD_LICENSING_V3_TEMPORARY_SET` is asynchronous; clients poll `MC_CMD_LICENSING_V3_TEMPORARY_STATUS`.
- `MC_CMD_SET_TUNNEL_ENCAP_UDP_PORTS` can cause all functions to see a reset and reports this via `RESETTING`.
- `MC_CMD_VNIC_ENCAP_RULE_ADD` rejects duplicate, unsupported, overlapping, or table-full rules via documented firmware errors and returns a handle for later removal.

## State And Data Effects

- The header itself has no mutable state.
- Consumers use these macros to read and mutate firmware-managed NIC state: v-port MAC/VLAN configuration, EVB port limits, interrupt generation, boot support state, PSU voltage settings, function identity, offline BIST mode, OTP/fuse diagnostic data, licensing state, parser-dispatcher settings, board port mode overrides, workaround masks, PCIe function privileges, VF link-state mode, tunnel parser UDP ports, and VNIC encapsulation rule tables.
- Privilege category macros classify command access as `SRIOV_CTG_GENERAL`, `SRIOV_CTG_ADMIN`, or `SRIOV_CTG_INSECURE`; this is part of the authorization contract used by command dispatch and SR-IOV policy.
- Variable-length response/input macros encode protocol bounds, including distinct MCDI1 and MCDI2 maxima. Drivers must size buffers using the negotiated transport capacity, not only the fixed field offsets.
- The licensing and VNIC rule commands expose durable or semi-durable state:
  - V3 temporary licenses survive MC reboot but are erased on adapter power cycle.
  - VNIC encapsulation add returns a rule handle that must be retained by the caller for removal.
  - Port mode override survives warm MC reboot but is reset by cold reboot.

## Dependencies

- This chunk depends on earlier definitions in the same header for common privilege category names, MCDI packing conventions, related command families, and enum namespaces referenced in comments.
- Several field comments reference constants defined outside this chunk:
  - `MC_CMD_VPORT_ALLOC` and v-port flags such as `FLAG_VLAN_RESTRICT`.
  - `LICENSED_APP_ID_xxx`, `LICENSED_V3_APPS_xxx`, and `LICENSED_V3_FEATURES_xxx`.
  - `TLV_PORT_MODE_*`.
  - `MC_CMD_WORKAROUND`.
  - `MAE_MPORT_SELECTOR_ASSIGNED` and `MAE_MCDI_ENCAP_TYPE`.
  - `MC_CMD_GET_PARSER_DISP_INFO` with `OP_GET_SUPPORTED_VNIC_ENCAP_RULE_MATCHES`.
- Driver call sites outside this chunk are expected to use MCDI helper APIs to pack/unpack little-endian fields, set bitfields by LBN/WIDTH macros, submit commands, and interpret firmware error codes such as `ENOENT`, `EINVAL`, `EAGAIN`, `EALREADY`, `EOPNOTSUPP`, and `ENOSPC`.
- Some comments reference external design documents or firmware internals, including V3 licensing material, ServerLock/TSA behavior, and function-personality specifications.

## Risks And Invariants

- Wire-layout exactness is the main invariant. Changing any command ID, field offset, length, bit number, width, array count formula, or max length can break ABI compatibility between driver and firmware.
- This chunk starts mid-command, so `MC_CMD_RSS_CONTEXT_GET_FLAGS` cannot be fully understood from this range alone. In particular, response length and context fields are defined before line 15709.
- The header is generated-style protocol data. Manual edits risk desynchronizing the Linux driver from firmware definitions.
- Commands with `SRIOV_CTG_INSECURE` or admin privileges are security-sensitive. Misclassifying `SET_PSU`, fuse reads/diagnostics, offline BIST, privilege modification, tunnel-port programming, or port-mode override could expose unsafe operations to the wrong function.
- `MC_CMD_PRIVILEGE_MASK_IN_DO_CHANGE` uses the high bit of `NEW_MASK` as a write-enable flag. Callers that omit it perform only a read; callers that set it unintentionally may change privileges.
- Several fields are network-order byte arrays rather than host-order integers, notably MAC addresses, ethertype, VLAN VID wrapper data, destination IP, and destination port in encapsulation rules. Packing them as native-endian integers would produce wrong firmware matches.
- Variable-length arrays must respect both count fields and transport maxima. The `*_NUM(len)` formulas assume a valid response length at or above the fixed prefix; callers must avoid underflowing length arithmetic.
- The VNIC encapsulation rule API documents nondeterministic behavior for overlapping rules. Driver-side validation is required because firmware may choose a random matching rule.
- Some command comments document reset side effects. Callers must be prepared for queue/function resets after v-port reconfiguration and tunnel UDP port changes.
- The final `#endif` closes the whole `MCDI_PCOL_H` include guard; any chunk merge or regeneration must preserve the single header guard boundary.

## Unresolved Cross-Chunk References

- The beginning of `MC_CMD_RSS_CONTEXT_GET_FLAGS` and related RSS context SET definitions are before this chunk.
- Definitions for v-switch/v-port allocation, v-adaptor creation, EVB port flags, parser-dispatcher info queries, MAE encapsulation enum values, workaround command enums, and licensed application/feature IDs are outside this range.
- The actual MCDI helper functions and command call sites in the sfc/siena driver are outside this header chunk, so buffer packing, locking, retry behavior, and firmware error handling cannot be verified here.
- Firmware-side implementations of these commands are not present in the Linux source tree chunk; documented reset behavior, privilege enforcement, async license processing, and rule-table limits are protocol contracts visible only through comments and macros here.
- The report covers the terminal chunk only and does not synthesize the final per-file research for `mcdi_pcol.h`.
