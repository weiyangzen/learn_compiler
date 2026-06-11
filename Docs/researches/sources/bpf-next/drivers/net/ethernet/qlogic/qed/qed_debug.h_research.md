# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_debug.h

Source group: `group-002615-c09465ed07cc`
Grouped report: `Docs/researches/groups/group-002615-c09465ed07cc_research.md`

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
