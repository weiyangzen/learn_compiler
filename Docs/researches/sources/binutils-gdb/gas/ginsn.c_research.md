# Research: sources/binutils-gdb/gas/ginsn.c

Source group: `group-000210-a907ddc3f2ae`
Grouped report: `Docs/researches/groups/group-000210-a907ddc3f2ae_research.md`

## `sources/binutils-gdb/gas/ginsn.c`
Purpose: implements GAS generic instruction (`ginsn`) creation, bookkeeping, printing, CFG construction, and SCFI-driven post-processing.

Important symbols/configuration: compiled only under `TARGET_USE_GINSN`; factories like `ginsn_new_*`, metadata setters/getters, label-to-ginsn map helpers, CFG helpers (`gcfg_build`, `gcfg_cleanup`, `gcfg_print`, `gcfg_get_bbs_in_prog_order`), and function-scope lifecycle APIs (`ginsn_data_begin`, `ginsn_data_end`, `ginsn_frob_label`). SCFI integration happens via `ginsn_pass_execute_scfi` and `scfi_emit_dw2cfi`.

Dependencies/integration: depends on `as.h`, `subsegs.h`, `ginsn.h`, `scfi.h`, `frchain_now->frch_ginsn_data`, string hash helpers, listing infrastructure, and source-location helper `as_where`. Targets are expected to emit correct jump/call/return ginsns for CFG accuracy.

Risks: CFG creation is intentionally conservative and rejects indirect jumps for SCFI (`gcfg_apt_p = false`). There is a likely cleanup bug in `gbb_cleanup`: `if (!bbp && !*bbp)` should almost certainly be `if (!bbp || !*bbp)`. Missing local jump labels degrade CFG with warnings. Unreachable-code warnings assume a prior reachability pass.

Study notes: the model treats user labels as explicit `GINSN_TYPE_SYMBOL` nodes to simplify CFG splitting; blocks are formed by recursive traversal following local conditional/unconditional branches.
