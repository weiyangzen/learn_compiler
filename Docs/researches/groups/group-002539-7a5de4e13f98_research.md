## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_npc.c`
- Purpose: core AF-side NPC control for OcteonTX2/CN20K. It initializes parser/KPU/MKEX state, manages MCAM entries and counters, installs default unicast/promisc/broadcast/all-multicast rules, and implements most NPC mailbox handlers.
- Important symbols/config: reserved-entry layout (`RSVD_MCAM_ENTRIES_PER_PF`, `RSVD_MCAM_ENTRIES_PER_NIXLF`), interface helpers (`is_npc_intf_{rx,tx}`), MCAM bank mapping (`npc_get_bank`), keyword pack/unpack (`npc_get_keyword`, `npc_fill_entryword`), KPU/MKEX loaders (`npc_load_kpu_profile`, `npc_load_mkex_profile`), resource init/free (`npc_mcam_rsrcs_init`, `npc_mcam_rsrcs_deinit`), mailbox handlers for alloc/free/read/write/shift/counter ops.
- Dependencies: heavy use of `rvu_read64`/`rvu_write64`, NIX helpers (`nix_get_nixlf`, MCE APIs), CGX pkind programming, firmware loading/mapping, CN20K-specific helpers (`npc_cn20k_*`), and rule-building code in `rvu_npc_fs.c`.
- Integration role: this is the ownership and lifetime layer for NPC hardware state. `rvu_npc_fs.c` prepares match/action content, but this file owns where entries live, how they are enabled, and how per-PF/VF defaults are kept coherent.
- Risks: large CN20K vs legacy split means every path has dual semantics; `rvu_npc_update_flowkey_alg_idx()` updates VF flow actions twice for default-entry changes; `rvu_npc_install_allmulti_entry()` uses `is_lbk_vf(...) && is_sdp_vf(...)`, which looks logically suspect because it only rejects a function that is both; MCAM/counter teardown is lock-sensitive and spread across many helpers.
- Study notes: understand the reserved default-entry indexing first, then MCAM keyword packing, then parser-profile loading. Those three pieces explain most later flow behavior.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_npc.h`
- Purpose: small internal header exposing a few NPC helpers across AF source files.
- Important symbols: `npc_enable_mask()`, `npc_load_kpu_profile()`, `npc_config_kpuaction()`, `npc_fwdb_prfl_img_map()`, and MCAM bitmap mutators `npc_mcam_{set,clear}_bit()`.
- Dependencies: relies on `struct rvu`, `struct npc_mcam`, and KPU profile types defined elsewhere.
- Integration role: bridges parser-profile code in `rvu_npc.c` with other AF modules without exporting the whole implementation surface.
- Risks: very small API, but it must stay synchronized with definitions in `rvu_npc.c`; the `Copyright (C) 2026` line is inconsistent with neighboring files and may just be a header typo.
- Study notes: this header mainly signals which helpers are intended to be shared internally.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_npc_fs.c`
- Purpose: flow-steering layer above raw MCAM programming. It discovers which packet fields are present in the active KEX profile, builds match keywords from `flow_msg`, tracks installed rules, and services flow install/delete/status mailbox requests.
- Important symbols/config: field-name table `npc_flow_names`, KEX scanners (`npc_scan_kex`, `npc_scan_ldata`, `npc_scan_parse_result`), overlap validation (`npc_check_overlap*`), feature synthesis (`npc_set_features`, `npc_handle_multi_layer_fields`), entry builders (`npc_update_entry`, `npc_update_flow`), rule-list helpers (`rvu_mcam_find_rule`, `rvu_mcam_add_rule`), and flow install path (`rvu_mbox_handler_npc_install_flow`).
- Dependencies: MCAM ownership APIs from `rvu_npc.c`, hash augmentation from `rvu_npc_hash.c`, CN20K entry formats, switchdev lock (`rswitch->switch_lock`), multicast group helpers, and mailbox structs from the wider AF code.
- Integration role: converts user/PF/VF flow requests into hardware-ready MCAM entries while enforcing what the currently programmed parser profile can actually match.
- Risks: behavior depends directly on live KEX register contents, so profile changes can silently change supported fields; `rvu_mbox_handler_npc_delete_flow()` checks `if (blkaddr)` before reading a counter, which skips valid block address `0`; `npc_update_dmac_value()` temporarily drops `mcam->lock` inside a caller-held iteration, making the lock discipline subtle.
- Study notes: the key idea is “scan hardware extraction layout first, then build matches against that discovered layout.” The overlap detection and multi-layer Ethertype/VLAN normalization are central.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_npc_fs.h`
- Purpose: internal header for flow-steering helpers and shared extraction-field macros.
- Important symbols/config: register-field masks `NPC_BYTESM`, `NPC_HDR_OFFSET`, `NPC_KEY_OFFSET`, `NPC_LDATA_EN`; helper exports `npc_update_entry()`, `npc_update_flow()`, and `npc_populate_mcam_mdata()`.
- Dependencies: expects `enum key_fields`, `struct flow_msg`, `struct mcam_entry_mdata`, CN20K entry types, and `struct rvu` from other headers.
- Integration role: isolates the common flow-to-entry transformation API used by both generic flow install code and hash/exact-match support.
- Risks: these macros encode hardware register layout locally, so drift from the actual register definitions would corrupt field discovery.
- Study notes: `mcam_entry_mdata` is the abstraction that lets one code path populate either legacy `mcam_entry` or CN20K `cn20k_mcam_entry`.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_npc_hash.c`
- Purpose: two related subsystems. First, IPv6/hash extraction support for KEX fields using a Toeplitz-like hash. Second, exact-match table management for MAC filtering, including 4-way MEM table, CAM fallback, and per-port drop rules tied to MCAM.
- Important symbols/config: hash primitives (`rvu_npc_wide_extract`, `rvu_npc_lshift_key`, `rvu_npc_toeplitz_hash`, `npc_field_hash_calc`), KEX hash programming (`npc_program_mkex_hash`, `npc_update_field_hash`), exact-table alloc/free/update routines, promisc toggles, and `rvu_npc_exact_init()` which probes capability bits and installs drop-on-non-hit MCAM rules.
- Dependencies: uses `rvu_npc_fs` entry builders, secret-key/default-profile data from `rvu_npc_hash.h`, CGX/PF mapping, MCAM enable/write APIs, and exact-match related mailbox request types.
- Integration role: extends normal MCAM flow steering with compressed IPv6 matching and a separate exact-match database used for DMAC filtering and promisc gating.
- Risks: `rvu_npc_exact_add_table_entry()` deallocates the hardware table entry if drop-rule lookup fails after list insertion, but does not visibly remove the newly added software list/id state in that error path; `rvu_npc_exact_get_drop_rule_info()` returns the array slot `i` rather than the stored `drop_rule_idx`, which is only safe while both remain identical; many paths assume CGX-only exact-match support.
- Study notes: exact match is only enabled when `NPC_AF_CONST3` advertises it and RX KEX enables the exact-result nibble. The drop rule is the enforcement hook; exact entries only matter because they control whether that drop rule stays enabled.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_npc_hash.h`
- Purpose: shared definitions for hash extraction and exact-match support.
- Important symbols/config: secret keys (`RVU_NPC_HASH_SECRET_KEY*`), hash config macros (`KEX_LD_CFG_USE_HASH`, `KEX_LD_CFG_HASH`, `SET/GET_KEX_LD_HASH*`), `struct npc_mcam_kex_hash`, default profile `npc_mkex_hash_default`, exact-table enums/structs (`npc_exact_opc_type`, `npc_exact_table_entry`, `npc_exact_table`), and exported exact-match APIs.
- Dependencies: tied to NPC register macros and AF-owned structs from the rest of the driver.
- Integration role: central declaration point for both the programmable hash-extraction profile and the software bookkeeping around exact-match entries.
- Risks: duplicate declaration of `rvu_npc_exact_reset()` is present; comments indicate some fields are valid only in certain modes, so callers must respect those contracts; the fixed drop-rule capacity (`NPC_MCAM_DROP_RULE_MAX 30`) is a hard architectural limit in this layer.
- Study notes: the default hash profile defines two IPv6 hash slots for RX and TX, but they start disabled and are enabled dynamically based on actual KEX extraction width.

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/af/rvu_reg.c`
- Purpose: validates whether a requested hardware register offset belongs to an allowed range, currently only for NIX TX scheduler queue register maps.
- Important symbols/config: `struct reg_range`, `struct hw_reg_map`, static `txsch_reg_map[]`, and `rvu_check_valid_reg()`.
- Dependencies: depends on register-block enums like `NIX_TXSCH_LVL_*` and `TXSCHQ_HWREGMAP`.
- Integration role: acts as a guardrail for AF-controlled register access paths, likely for mailbox/debug operations that accept a register offset from another layer.
- Risks: only `TXSCHQ_HWREGMAP` is supported; all other maps hard-fail. Validity is range-table based, so omissions in `txsch_reg_map` would incorrectly reject legitimate registers.
- Study notes: it enforces 8-byte alignment first, masks the offset with the block’s mask, then range-checks against a compact whitelist.
