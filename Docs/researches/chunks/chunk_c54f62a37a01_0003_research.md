# Chunk Research: chunk_c54f62a37a01_0003

Source path: `sources/linux/include/linux/bnge/hsi.h`  
Line range: 12031-12609

## Scope and Role

This chunk is the tail of the generated BNGE HSI hardware/firmware interface header. It completes the `hwrm_nvm_install_update_output` result namespace started before the chunk, then declares firmware command request/response/error wire layouts for NVM flush, NVM variables, NVM defragmentation, VPD field access, NVM profile programming, firmware self-tests, doorbell records, and firmware health status discovery. The file ends at line 12609 with the `_BNGE_HSI_H_` include guard close, so this chunk also establishes that there are no later declarations in this header.

All declarations are ABI-facing C data contracts rather than executable logic. The header uses Linux fixed-width and endian-qualified types such as `u8`, `u32`, `u64`, `__le16`, `__le32`, and `__le64`; consumers must perform the usual CPU-to-little-endian conversions before sending HWRM commands.

## APIs and Data Contracts

The chunk exports these public structs and constants:

- `hwrm_nvm_install_update_output` tail fields and result constants: lines 12031-12049 finish result values including duplicate item, zero-length item, install checksum/data/authentication errors, item not found, item locked, `problem_item`, `reset_required`, and `valid`. The struct itself begins before this chunk, so merged research must stitch this section to the previous chunk.
- `struct hwrm_nvm_install_update_cmd_err`: lines 12052-12064 define an 8-byte command-error payload with `code` values for unknown, fragmentation error, no space, anti-rollback, no voltage regulator support, defrag failure, and unknown directory error.
- `struct hwrm_nvm_flush_input`, `hwrm_nvm_flush_output`, and `hwrm_nvm_flush_cmd_err`: lines 12066-12092 define the flush command request, response header, valid byte, and failure code namespace.
- `struct hwrm_nvm_get_variable_input`, `hwrm_nvm_get_variable_output`, and `hwrm_nvm_get_variable_cmd_err`: lines 12094-12149 define the read-variable command. The input carries `dest_data_addr`, bit/length field `data_len`, `option_num`, up to four indices, `dimensions`, and flags for factory defaults and validation. The output returns `data_len`, `option_num`, a validation flag, and `valid`. Error codes include variable-not-exist, corrupt variable, short length, invalid index, access denied, callback failure, invalid data length, and no memory.
- `struct hwrm_nvm_set_variable_input`, `hwrm_nvm_set_variable_output`, and `hwrm_nvm_set_variable_cmd_err`: lines 12151-12209 define the write-variable command. The input mirrors get-variable but uses `src_data_addr` and adds flags for force flush, encryption mode, and factory default writes. The command-error namespace largely mirrors get-variable but adds action-not-supported and uses shifted numeric values.
- `struct hwrm_nvm_defrag_input`, `hwrm_nvm_defrag_output`, and `hwrm_nvm_defrag_cmd_err`: lines 12211-12241 define a 24-byte defrag request with `NVM_DEFRAG_REQ_FLAGS_DEFRAG`, plus a response and command errors for fail/check-fail.
- `struct hwrm_nvm_get_vpd_field_info_input`, `hwrm_nvm_get_vpd_field_info_output`, and `hwrm_nvm_get_vpd_field_info_cmd_err`: lines 12243-12275 define VPD field query by two-byte `tag_id`, returning a fixed 256-byte `data` payload and `data_len`. Errors include not cached, VPD parse failed, and invalid tag id.
- `struct hwrm_nvm_set_vpd_field_info_input` and `hwrm_nvm_set_vpd_field_info_output`: lines 12277-12298 define VPD field update from `host_src_addr`, `tag_id`, and `data_len`; no command-error struct is visible in this chunk.
- `struct hwrm_nvm_set_profile_input`, `hwrm_nvm_set_profile_output`, `hwrm_nvm_set_profile_cmd_err`, and `hwrm_nvm_set_profile_sb`: lines 12300-12368 define profile programming with `src_data_addr`, option count, flags for force flush/validate only/factory default, profile type `EROCE`, error index reporting, and a 16-byte sideband option descriptor.
- `struct hwrm_selftest_qlist_input` and `hwrm_selftest_qlist_output`: lines 12370-12413 define the query-list command for firmware self-tests. The output reports `num_tests`, available/offline test bitmaps, timeout, eight 32-byte test names, target BER support levels, and `valid`.
- `struct hwrm_selftest_exec_input` and `hwrm_selftest_exec_output`: lines 12415-12454 define self-test execution request/response bitmaps for NVM, link, register, memory, PCIe SerDes, and Ethernet SerDes tests. The response separates `requested_tests` from `test_success`.
- `struct hwrm_selftest_irq_input` and `hwrm_selftest_irq_output`: lines 12456-12473 define a minimal IRQ self-test request/response.
- `struct dbc_dbc`: lines 12475-12512 define an 8-byte doorbell completion/control record with index, epoch, toggle, XID, path, valid/debug bits, and doorbell type values including SQ/RQ/SRQ/CQ/NQ arm variants.
- `struct db_push_start`, `db_push_end`, and `db_push_info`: lines 12514-12565 define 64-bit push-doorbell words and push metadata. These constants encode index, producer-index low/high bits, XID, path/debug bits, and push-start/push-end type values.
- `struct fw_status_reg`: lines 12567-12582 defines a 32-bit firmware status word with ready code and flags for degraded image, recoverable state, crashdump state, shutdown, crashed-without-master, recovering, and manufacturing debug status.
- `struct hcomm_status` and `HCOMM_STATUS_STRUCT_LOC`: lines 12584-12607 define an 8-byte host-communication status block with a signature/version word and firmware-status-location descriptor. The location can point at PCIe config, GRC, BAR0, or BAR1 address spaces, with offset stored in bits 2..31. The fixed structure location is `0x31001F0`.

## Control Flow and Usage Signals

This chunk has no functions, branches, or direct control-flow statements. Runtime control flow is imposed by HWRM consumers that allocate these exact structs, populate fields, send commands, and interpret firmware responses.

Visible in-tree usage confirms several command paths:

- NVM get/set variable structs are used by BNXT devlink parameter code. The driver allocates DMA backing for variable payloads, fills `dest_data_addr` or `src_data_addr`, `data_len`, `option_num`, optional index/dimensions, then sends `HWRM_NVM_GET_VARIABLE` or `HWRM_NVM_SET_VARIABLE`. It treats `NVM_GET_VARIABLE_CMD_ERR_CODE_VAR_NOT_EXIST` as unsupported rather than as a generic transport failure.
- NVM defrag is used during firmware update-area resizing. When NVRAM update-area growth fails with no space, the driver sends `HWRM_NVM_DEFRAG` with `NVM_DEFRAG_REQ_FLAGS_DEFRAG`, then retries allocation.
- Self-test query and execution structs are used by ethtool initialization and self-test execution. The query command discovers firmware-advertised tests and timeout; the execution command sends a bitmap and reads `test_success`.
- Firmware health code maps `HCOMM_STATUS_STRUCT_LOC`, validates `HCOMM_STATUS_SIGNATURE_MASK`/`HCOMM_STATUS_SIGNATURE_VAL`, reads `hcomm_status.fw_status_loc`, and later checks `FW_STATUS_REG_CRASHED_NO_MASTER` to route firmware recovery through OP-TEE.

Request structs follow the common HWRM header prefix of `req_type`, `cmpl_ring`, `seq_id`, `target_id`, and `resp_addr`; response structs follow `error_code`, `req_type`, `seq_id`, `resp_len`, payload, padding, and a final `valid` byte. This chunk depends on earlier command ID definitions such as `HWRM_NVM_SET_PROFILE`, `HWRM_NVM_GET_VPD_FIELD_INFO`, `HWRM_NVM_SET_VPD_FIELD_INFO`, `HWRM_NVM_DEFRAG`, `HWRM_NVM_FLUSH`, `HWRM_NVM_GET_VARIABLE`, `HWRM_NVM_SET_VARIABLE`, `HWRM_SELFTEST_QLIST`, `HWRM_SELFTEST_EXEC`, and `HWRM_SELFTEST_IRQ`.

## State and Binary Layout

The state represented here is firmware-owned or device-doorbell state:

- NVM variable state is addressed by option number plus dimensional indices; get/set commands move variable payloads through host DMA addresses.
- NVM profile state is batched through a host source buffer plus `option_count`, with per-option sideband descriptors in `hwrm_nvm_set_profile_sb`.
- VPD field state is addressed by a two-byte tag id and either returned inline in a 256-byte response buffer or updated from host memory.
- Self-test state is represented by capability bitmaps, offline-test bitmaps, timeouts, and result bitmaps.
- Doorbell state is encoded as packed index/producer-index/XID/path/type fields in 32-bit or 64-bit records, with valid, epoch, toggle, and debug-trace bits.
- Firmware health state is represented by `fw_status_reg` and discoverable via the host communication status structure at `HCOMM_STATUS_STRUCT_LOC`.

The comments specify bit sizes for each struct, and the field order is part of the hardware/firmware ABI. Padding arrays such as `unused_0` and `unused_2` are explicit layout fields and should not be removed or repurposed by hand. Since the file header says it is automatically generated, durable changes should originate in the HSI generator/source specification, not manual edits here.

## Dependencies

The chunk depends on:

- Kernel typedefs and endian annotations for `u8`, `u32`, `u64`, `__le16`, `__le32`, and `__le64`.
- The HWRM request/response framing defined earlier in `hsi.h`.
- Command ID constants defined earlier in the same file.
- Driver-side request helpers outside this header, including `hwrm_req_init`, `hwrm_req_dma_slice`, `hwrm_req_hold`, `hwrm_req_send`, `hwrm_req_send_silent`, `hwrm_req_drop`, and timeout setup helpers.
- Firmware/NVM option constants such as `NVM_OFF_NVM_CFG_VER`, `NVM_OFF_RDMA_CAPABLE`, and related devlink metadata that are not defined in this chunk.
- Doorbell writer/reader code that must apply these masks and shifts consistently with device MMIO ordering rules.
- Firmware health mapping helpers and macros such as `BNXT_FW_HEALTH_WIN_OFF`, `BNXT_FW_HEALTH_REG_TYPE`, and status predicates that interpret `fw_status_reg`.

## Risks and Edge Cases

- The chunk starts in the middle of `hwrm_nvm_install_update_output`. Any chunk merge that treats line 12031 as an independent declaration will miss the struct opening, earlier fields, and earlier result values.
- All multi-byte HWRM fields are little-endian. Consumers that assign host-endian integers directly to `__le16`, `__le32`, or `__le64` fields can send invalid firmware commands or misinterpret responses.
- Several length fields are easy to misread. NVM variable `data_len` is used by consumers as a bit count for options, whereas VPD/profile data lengths are byte-oriented payload lengths. This mismatch is a likely integration bug source.
- The NVM set-variable `flags` byte combines a low force-flush bit, an encryption-mode mask shifted by one, unused bits, and a high factory-default bit. Overwriting the whole byte without masking can unintentionally request factory-default writes or encryption modes.
- `hwrm_nvm_get_vpd_field_info_output.data` is a fixed 256-byte inline buffer. Callers must honor `data_len` and not assume string termination.
- Firmware status discovery relies on `HCOMM_STATUS_SIGNATURE_VAL`; if the signature is absent, consumers fall back to chip-specific status locations. A stale or mismatched generated header can break firmware health polling very early in device bring-up.
- Doorbell masks use both 32-bit `UL` and 64-bit `ULL` constants. Code that stores packed push doorbell values in too-small integer types will truncate XID, producer-index high bits, path, or type fields.
- `valid` fields terminate most response layouts. Consumers generally must not trust response payloads until the HWRM transport has completed and the valid byte is observed according to the driver's response protocol.

## Unresolved Cross-Chunk References

- The beginning of `hwrm_nvm_install_update_output` and its earlier result constants are in the previous chunk.
- Command IDs for all HWRM operations named here are earlier in this file.
- Generic HWRM header structs, TLV definitions, error response structs, and helper macros are earlier in this file.
- The concrete firmware option numbers and devlink parameter tables used with get/set variable commands are outside this chunk.
- There is a sibling generated header, `sources/linux/include/linux/bnxt/hsi.h`, with near-identical symbols and driver usage under `drivers/net/ethernet/broadcom/bnxt`; merged research should clarify whether BNGE-specific consumers exist elsewhere or whether this header tracks the BNXT HSI contract for a related driver.
- The generator/source schema for this auto-generated header is not visible in this chunk, so provenance, versioning, and regeneration procedure remain unresolved.
