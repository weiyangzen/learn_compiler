# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_dbg_hsi.h

Source group: `group-002614-9a36e3410a52`
Grouped report: `Docs/researches/groups/group-002614-9a36e3410a52_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_dbg_hsi.h`
- Purpose: hardware/software interface definition for QED debug tooling. It declares block IDs, binary debug buffer types, packed metadata/result structs, configuration enums, and public APIs for collecting and parsing debug dumps.
- Major symbol groups: `enum block_id` names hardware blocks; `enum bin_dbg_buffer_type` classifies embedded binary tables; `enum dbg_status` is the cross-module error/status ABI; `enum ilt_clients` is shared with context-management code for ILT client numbering.
- Data-model highlights: many structs are packed around bitfield macros rather than C bitfields, e.g. `dbg_attn_reg_result`, `dbg_dump_reg`, `dbg_idle_chk_rule`, `dbg_bus_block_data`, `mcp_trace_format`. These layouts are effectively firmware/debug ABI and must remain stable.
- Public function surface splits into two families: hardware collection (`qed_dbg_grc_dump()`, `qed_dbg_idle_chk_dump()`, `qed_dbg_mcp_trace_dump()`, FIFO/protection/assert APIs, attention read/print) and user-space style parsing helpers (`qed_get_*_results_buf_size()`, `qed_print_*_results()`, metadata setters/free).
- Integration role: this header is not an implementation file, but it defines the contracts used by debug subsystems to interpret binary array blobs, NVRAM trace metadata, wide-bus register dumps, and per-HW-function state in `struct dbg_tools_data` / `struct dbg_tools_user_data`.
- Dependencies: pulls in Linux basic headers plus `struct qed_hwfn`, `struct qed_ptt`, and `struct fw_info` from elsewhere. It assumes callers understand GRC/PTT access and device-specific binary data provisioning.
- Risks: the file is ABI-heavy. Offsets, masks, enum ordering, and array sizes such as `blocks[132]`, `storms[6]`, `mode_enable[40]`, `MAX_NAME_LEN` are compatibility-sensitive. Changes here can silently break dump parsing even if compilation still succeeds.
- Study notes: treat this as a schema document. Follow one pipeline end-to-end: binary tables -> `qed_dbg_set_bin_ptr()` -> dump API -> parse/print API, while cross-referencing the matching `dbg_*` struct definitions.
