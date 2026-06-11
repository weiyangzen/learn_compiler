## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_nvm.c`
- Purpose: implements ICE flash/NVM access, Shadow RAM reads, flash bank discovery, version extraction, checksum/activation commands, and PLDM-style firmware update adminq helpers.
- Important symbols: `ice_aq_read_nvm`, `ice_read_flat_nvm`, `ice_aq_update_nvm`, `ice_aq_erase_nvm`, `ice_acquire_nvm`/`ice_release_nvm`, `ice_determine_active_flash_banks`, `ice_init_nvm`, `ice_nvm_validate_checksum`, `ice_nvm_write_activate`, `ice_nvm_set_pkg_data`, `ice_nvm_pass_component_tbl`.
- Dependencies/configuration: relies on AdminQ descriptor helpers from `ice_common.h`, MMIO register reads via `rd32(GLNVM_*)`, cached state in `hw->flash`, Linux allocators (`vzalloc`, `kcalloc`), endian helpers, and resource locking through `ice_acquire_res`/`ice_release_res`.
- Integration role: this is the NVM control plane for device bring-up and update flows. `ice_init_nvm` populates flash geometry, active/inactive bank metadata, CSS header lengths, and active-bank version info used by the rest of the driver.
- Risks: many routines depend on exact firmware layout/bit encodings; `ice_read_flat_nvm` can partially fill the caller buffer before failing; `ice_init_nvm` logs but ignores active OROM/netlist read failures and still returns success; CIVD scanning assumes 512-byte alignment and checksum semantics; blank-NVM mode is explicitly unsupported and hard-fails.
- Study notes: Shadow RAM reads are constrained both by `ICE_AQ_MAX_BUF_LEN` and sector boundaries; bank selection is derived from Shadow RAM control bits plus pointer/size words; PFA TLV walking is guarded with `check_add_overflow`; inactive-bank version helpers are thin wrappers over the same banked readers.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_nvm.h`
- Purpose: public NVM interface for the ICE driver subset, exposing read/update/activation/version APIs and the Option ROM CIVD layout.
- Important symbols: packed `struct ice_orom_civd_info` and prototypes for `ice_init_nvm`, Shadow RAM/NVM accessors, version getters, checksum/activation helpers, and PLDM package/component update commands.
- Dependencies/configuration: depends on core driver types such as `struct ice_hw`, `struct ice_sq_cd`, `struct ice_nvm_info`, `struct ice_orom_info`, and `struct ice_netlist_info` from shared headers.
- Integration role: this header is the contract layer between NVM implementation and the rest of the driver; it keeps firmware-update and flash-inspection entry points centralized.
- Risks: ABI-sensitive struct packing matters for `ice_orom_civd_info`; callers must understand locking/ownership expectations because the header exposes both low-level AQ commands and higher-level helpers.
- Study notes: exported surface is broad, but only a few calls are likely common on hot paths: `ice_init_nvm`, `ice_read_sr_word`, checksum validation, and inactive-bank version queries.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_osdep.h`
- Purpose: Linux OS adaptation layer for register I/O, polling, DMA memory description, and driver debug logging.
- Important symbols: `wr32`/`rd32`/`wr64`/`rd64`, `rd32_poll_timeout`, `ice_flush`, `struct ice_dma_mem`, `ice_debug`, and `ice_debug_array`.
- Dependencies/configuration: binds the common ICE code to Linux kernel facilities such as `readl`/`writel`, `read_poll_timeout`, `dev_dbg`/`dev_info`, and conditional behavior under `CONFIG_DYNAMIC_DEBUG`, `DEBUG`, and `CONFIG_64BIT`.
- Integration role: foundational portability header used across the driver; parser/NVM code here depends on its MMIO and debug macros.
- Risks: debug behavior changes substantially by build config, so log visibility and array-dump formatting are not stable across kernels; register access macros assume valid `hw_addr` mapping and no extra barriers beyond what the accessors provide.
- Study notes: the non-`CONFIG_DYNAMIC_DEBUG` fallback still honors `hw->debug_mask`, which is why parser/NVM code can cheaply sprinkle `ice_debug` calls.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_parser.c`
- Purpose: decodes packaged parser sections from `hw->seg` into in-memory tables, provides lookup/match helpers, and exposes parser/profile configuration APIs.
- Important symbols: generic builders `ice_parser_sect_item_get` and `ice_parser_create_table`; per-section parsers such as `ice_imem_parse_item`, `ice_metainit_parse_item`, `ice_pg_cam_parse_item`, `ice_bst_parse_item`; match helpers `ice_pg_cam_match`, `ice_bst_tcam_match`, `ice_ptype_mk_tcam_match`; top-level API `ice_parser_create`, `ice_parser_destroy`, `ice_parser_run`, `ice_parser_profile_init`.
- Dependencies/configuration: depends heavily on layout constants and structs from `ice_parser.h`, package enumeration helpers like `ice_pkg_enum_entry`/`ice_pkg_enum_section`, debug macros from `ice_osdep.h`, and runtime execution in `ice_parser_rt.c`.
- Integration role: converts DDP/package binary sections into software model tables used by the parser runtime and by profile generation for SW/ACL/FD/RSS blocks.
- Risks: extensive unaligned and typed pointer casts (`u64 *`, `u32 *`, `u16 *`) assume package data is suitably laid out; parsing correctness is tightly coupled to bitfield offsets and section sizes; `ice_ternary_match_byte` is subtle and worth validating carefully because matching semantics are easy to misread.
- Study notes: `no_offset` controls whether table indices come from section header offsets or are packed from zero; boost label parsing infers semantic label types by string prefixes; tunnel/DVM reconfiguration mutates parsed boost TCAM entries in place, so parser instances are stateful after creation.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_parser.h`
- Purpose: declares parser table formats, runtime state, result/profile structures, table sizes, and public parser APIs.
- Important symbols: core table structs (`ice_imem_item`, `ice_pg_cam_item`, `ice_bst_tcam_item`, `ice_xlt_kb`), runtime `struct ice_parser_rt`, outputs `struct ice_parser_result` and `struct ice_parser_profile`, and APIs such as `ice_parser_create`, `ice_parser_run`, `ice_parser_*_tunnel_set`.
- Dependencies/configuration: reflects hardware/package ABI through fixed entry sizes, table sizes, field widths, GPR indexes, and marker/flag capacities; depends on `ICE_FLOW_PTYPE_MAX` and `enum ice_block` from shared headers.
- Integration role: this header is the schema for the software parser emulator and profile builder; `ice_parser.c` fills these tables, and `ice_parser_rt.c` executes against them.
- Risks: many structs mirror packed hardware/package encodings conceptually but are stored as decoded software objects, so any mismatch between constants and package format breaks parsing globally; table sizes are compile-time fixed and assume package content respects those bounds.
- Study notes: GPR and marker constants are the key map for understanding runtime behavior; `flags_sw/acl/fd/rss` are distinct outputs, but only SW/FD/RSS are populated in the visible runtime code.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_parser_rt.c`
- Purpose: software execution engine for the parsed ICE parser program, including GPR/flag state management, boost/parse-graph matching, limited ALU execution, marker/protocol accumulation, and result synthesis.
- Important symbols: lifecycle `ice_parser_rt_reset`, `ice_parser_rt_pktbuf_set`, `ice_parser_rt_execute`; key builders `ice_bst_key_init`, `ice_pk_build`; execution helpers `ice_alu_exe`, `ice_alu_pg_exe`, `ice_proto_off_update`, `ice_marker_update`, `ice_result_resolve`.
- Dependencies/configuration: depends on parser tables built in `ice_parser.c`, constants/structs from `ice_parser.h`, and debug helpers from `ice_osdep.h`.
- Integration role: called by `ice_parser_run` to emulate hardware parsing over a packet buffer and produce a `struct ice_parser_result`, including derived key-builder flags.
- Risks: ALU support is partial in the visible code (`MOV_ADD`, `ADD`, `ORLT`, `OREQ`, `SETEQ`, `MOV_XOR`, etc. only), so unsupported opcodes degrade to debug-only no-ops; `ice_err_add` appears to update `pu->flg_val` instead of `pu->err_val`, which looks like a likely bug in pending error propagation; `ice_reg_bit_sel` ignores its `reg_idx` parameter and always indexes from `ICE_GPR_HV_IDX`, also suspicious for non-HV register extraction; result synthesis fills `flags_sw`, `flags_fd`, and `flags_rss` but not `flags_acl`.
- Study notes: execution order is governed by `pg_prio`; boost hits can selectively override iMEM ALUs and/or PG key generation; parser stops on last-round, HO beyond packet length, or parse-graph miss, but still resolves a partial result.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_pf_vsi_vlan_ops.c`
- Purpose: initializes per-VSI VLAN operation function pointers for PF-owned VSIs based on single-VLAN vs double-VLAN mode.
- Important symbols: `ice_pf_vsi_init_vlan_ops`.
- Dependencies/configuration: depends on `ice_is_dvm_ena(&vsi->back->hw)` and operation implementations declared elsewhere such as `ice_vsi_add_vlan`, `ice_vsi_ena_outer_stripping`, `ice_vsi_ena_inner_insertion`, and RX filtering helpers.
- Integration role: small policy shim that binds a `struct ice_vsi` to the correct inner- or outer-VLAN method table during setup.
- Risks: only one of `outer_vlan_ops` or `inner_vlan_ops` is initialized in each branch, so stale function pointers in the other struct could matter if callers misuse the wrong ops set; no NULL guards for `vsi` or `vsi->back`.
- Study notes: add/delete/filtering callbacks are shared across modes; only stripping/insertion target changes with DVM enablement.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_pf_vsi_vlan_ops.h`
- Purpose: declares the PF VSI VLAN-ops initializer.
- Important symbols: forward declaration of `struct ice_vsi` and prototype `ice_pf_vsi_init_vlan_ops`.
- Dependencies/configuration: includes `ice_vsi_vlan_ops.h` so consumers see the ops struct definitions.
- Integration role: lightweight interface header for the VLAN-ops policy shim in the `.c` file.
- Risks: minimal here; behavior is entirely in the implementation.
- Study notes: this header is intentionally narrow, suggesting PF VLAN-op setup is meant to be invoked, not extended through additional helpers in this unit.

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_protocol_type.h`
- Purpose: defines protocol/type enums, metadata bit meanings, protocol header structs, and extraction-table structures used for packet classification and recipe/key-building logic.
- Important symbols: `enum ice_protocol_type`, `enum ice_prot_id`, `enum ice_sw_tunnel_type`, metadata flag macros like `ICE_PKT_VLAN_MASK`/`ICE_PKT_TUNNEL_MASK`, `union ice_prot_hdr`, `struct ice_protocol_entry`, `struct ice_prot_ext_tbl_entry`, `struct ice_prot_lkup_ext`.
- Dependencies/configuration: tied to kernel networking types (`ETH_ALEN`, `__be16`, `__be32`, `__be64`) and to recipe/key-builder concepts via `ICE_NUM_WORDS_RECIPE`, `ICE_MAX_CHAIN_RECIPE`, and `struct ice_fv_word` from shared code.
- Integration role: central vocabulary/header-layout definition layer for parser/profile/recipe code; it maps software protocol concepts to hardware IDs and provides structs for offset extraction.
- Risks: many constants encode hardware protocol IDs and metadata layouts directly, so mistakes propagate into classification and rule programming; mixed semantic reuse of `255` for both metadata protocol and invalid protocol needs careful caller handling.
- Study notes: the MDID comments are valuable reference material for interpreting parser results and metadata-based lookups; `ICE_VNI_OFFSET` and the protocol-header structs are the ABI-relevant pieces for tunnel-aware extraction logic.
