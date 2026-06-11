## `sources/bpf-next/include/linux/bnge/hsi.h`

This chunk is a hardware/software interface header for Broadcom/BNGE firmware commands and register/doorbell formats. It defines packed ABI-facing C structs and bit constants for HWRM NVM operations, self-tests, doorbell records, firmware status, and host communication status.

Important visible symbols include HWRM request/response structs for NVM variable access, VPD field access, NVM flush/defrag/profile operations, and self-test query/execute/IRQ flows. Most command structs share the standard HWRM envelope fields: `req_type`, `cmpl_ring`, `seq_id`, `target_id`, and `resp_addr`; responses return `error_code`, echoed request metadata, `resp_len`, and a trailing `valid` byte. DMA buffer addresses appear as `dest_data_addr`, `src_data_addr`, or `host_src_addr`.

NVM-related error detail structs include `hwrm_nvm_install_update_cmd_err`, `hwrm_nvm_flush_cmd_err`, `hwrm_nvm_get_variable_cmd_err`, `hwrm_nvm_set_variable_cmd_err`, `hwrm_nvm_defrag_cmd_err`, `hwrm_nvm_get_vpd_field_info_cmd_err`, and `hwrm_nvm_set_profile_cmd_err`. The constants document firmware-level failure causes such as anti-rollback, no space, access denied, invalid length, corrupt variable, invalid index, callback failure, and provisioning errors.

Configuration-oriented symbols include option numbers, dimensions and indexes for NVM variables/profile blocks, `FORCE_FLUSH`, `FACTORY_DEFAULT`, `VALIDATE_ONLY`, and encryption mode bits for `hwrm_nvm_set_variable_input`. The profile path currently exposes `NVM_SET_PROFILE_REQ_PROFILE_TYPE_EROCE`.

Self-test definitions expose available/offline/requested/success bitmasks for NVM, link, register, memory, PCIe SerDes, and Ethernet SerDes tests. `hwrm_selftest_qlist_output` also carries `test_name[8][32]`, a timeout, and eyescope target BER support levels from `1e8` through `1e12`.

The lower part defines ABI-relevant MMIO/doorbell and status layouts: `dbc_dbc`, `db_push_start`, `db_push_end`, `db_push_info`, `fw_status_reg`, and `hcomm_status`. These use masks/shifts for index, XID, path, type, producer index fields, debug tracing, firmware readiness/degraded/crash/recovery states, and host communication signature/version. `HCOMM_STATUS_STRUCT_LOC` is defined as `0x31001F0UL`.

Dependencies are Linux fixed-width/endian types such as `u8`, `u32`, `u64`, `__le16`, `__le32`, and `__le64`. The file is ABI-sensitive: field order, padding arrays, byte sizes in comments, endianness annotations, and valid-byte placement are part of the contract with firmware/hardware.

Integration role: driver code will populate these structs, DMA or MMIO them to firmware, then parse response/error structures using the constants here. The doorbell/status structs are likely used for low-level queue notification and firmware-health polling.

Risks and study notes: do not casually reorder fields, remove padding, change integer widths, or reinterpret little-endian fields as CPU-native without conversion. Bitfield constants use masks and shifts rather than C bitfields, which is appropriate for hardware ABI stability. The chunk starts mid-definition with `fine NVM...`, so that visible token is incomplete/truncated context rather than enough evidence of the original source line.
