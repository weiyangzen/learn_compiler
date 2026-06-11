## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_debug.c`
Purpose: this is the QED driver’s in-kernel debug collection and decode engine. It knows how to collect multiple hardware/firmware debug artifacts from a NIC function, serialize them into sectioned dump buffers, and optionally turn some of those binary dumps back into human-readable text.

Important symbols/configuration:
- Static metadata tables drive almost everything: `s_chip_defs`, `s_storm_defs`, `s_hw_type_defs`, `s_grc_param_defs`, `s_rbc_reset_defs`, `s_rss_mem_defs`, `s_vfc_ram_defs`, `s_big_ram_defs`, `s_phy_defs`, `s_split_type_defs`, plus the idle-check predicate table `cond_arr`.
- Runtime state lives in `p_hwfn->dbg_info`, `p_hwfn->dbg_arrays`, `p_hwfn->dbg_user_info`, and `cdev->dbg_features`. The debug arrays are firmware-supplied binary schemas loaded by `qed_dbg_pf_init()` / `qed_dbg_set_bin_ptr()`.
- Dumps use a uniform self-describing format: section header, named params, payload, and a terminal `"last"` section with CRC (`qed_dump_last_section`).
- Main collectors are `qed_grc_dump`, `qed_idle_chk_dump`, `qed_mcp_trace_dump`, `qed_reg_fifo_dump`, `qed_igu_fifo_dump`, `qed_protection_override_dump`, `qed_fw_asserts_dump`, and `qed_ilt_dump`.
- Main parsers/formatters are `qed_parse_idle_chk_dump`, `qed_parse_mcp_trace_dump`, `qed_parse_reg_fifo_dump`, `qed_parse_igu_fifo_dump`, `qed_parse_protection_override_dump`, and `qed_parse_fw_asserts_dump`.
- Feature dispatch is centralized in `qed_features_lookup[]`, `qed_dbg_dump()`, `format_feature()`, `qed_dbg_feature()`, and `qed_dbg_all_data()`.

Dependencies and integration role:
- Heavily coupled to QED hardware access and management helpers: `qed_rd/qed_wr`, DMAE (`qed_dmae_grc2host`), pretend APIs, MCP/NVRAM access (`qed_mcp_*`), context manager/ILT state, and register/address macros from HSI headers.
- Uses firmware debug schemas embedded after init data in `cdev->firmware->data`; the code does not define those schemas, it interprets them.
- Integrates with driver lifecycle via `qed_dbg_pf_init()` and `qed_dbg_pf_exit()`, and with per-engine selection via `cdev->engine_for_debug`.
- Some dumps actively change device state while collecting: unresetting blocks, halting/resuming MCP, masking parities, stalling storms, resetting the debug block, and issuing PF/VF/port pretends.

Risks:
- Very schema-sensitive: offsets, bitfields, and mode trees from firmware binary blobs must match exactly; corrupted or mismatched debug arrays can break parsing or cause misleading output.
- The file mixes collection, serialization, parsing, formatting, and orchestration in one large unit, which raises maintenance risk.
- Shared mutable state is spread across globals and device fields (`s_app_ver`, `s_temp_buf`, `engine_for_debug`, feature buffers, debug params). Only `qed_dbg_all_data()` takes `qed_dbg_lock`; individual feature paths visibly rely on caller discipline.
- Several paths are unit/offset fragile. Two notable study targets are `qed_grc_dump_reg_entry_skip()`’s skip-length calculation and `qed_ilt_dump_pages_range()`’s partial-page copy path, both of which deserve careful byte-vs-dword review.
- Hardware-side effects are nontrivial; failure paths try to restore defaults, but correctness depends on MCP responsiveness and on successful cleanup.

Study notes:
- Read this file in layers: metadata tables -> low-level section/param serializers -> feature-specific dump producers -> text parsers -> generic feature wrapper APIs.
- The most important architectural idea is that dumps are data-driven by firmware-provided debug arrays plus per-chip static tables, not by hardcoded per-register scripts alone.
- The bottom third exposes the driver-facing API; the middle contains the dump logic; the upper half contains the hardware-specific schema and dump helpers.

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_debug.h`
Purpose: public header for the QED debug feature entry points exposed to the rest of the driver.

Important symbols/configuration:
- `enum qed_dbg_features` defines the supported feature set: `GRC`, `IDLE_CHK`, `MCP_TRACE`, `REG_FIFO`, `IGU_FIFO`, `PROTECTION_OVERRIDE`, `FW_ASSERTS`, and `ILT`.
- Declares the standard two-step API shape used by the `.c` file: `*_size()` to compute required buffer size, then `*_dump()` to fill a caller buffer.
- Also exposes aggregate helpers (`qed_dbg_all_data`, `qed_dbg_all_data_size`), generic dispatch (`qed_dbg_feature`, `qed_dbg_feature_size`), engine selection (`qed_get_debug_engine`, `qed_set_debug_engine`), and lifecycle hooks (`qed_dbg_pf_init`, `qed_dbg_pf_exit`).

Dependencies and integration role:
- Depends only on forward declarations of `struct qed_dev` and `struct qed_hwfn`; implementation details stay in `qed_debug.c`.
- Serves as the stable interface layer for other driver code to request raw debug artifacts without knowing the internal dump format.

Risks and study notes:
- API is buffer-oriented and weakly typed: callers must size correctly, pass raw storage, and interpret results out-of-band.
- Engine selection is global to `struct qed_dev`, so users of this API need to understand that feature collection is engine-scoped, not purely function-local.
- Study this header together with `qed_features_lookup[]` in the `.c` file; that table is the real implementation map behind these declarations.
