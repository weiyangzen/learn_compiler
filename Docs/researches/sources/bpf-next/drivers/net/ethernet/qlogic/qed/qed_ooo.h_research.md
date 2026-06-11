# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_ooo.h

Source group: `group-002621-a6b3fa77c09a`
Grouped report: `Docs/researches/groups/group-002621-a6b3fa77c09a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qed/qed_ooo.h`
- Purpose: defines the OOO buffer/isle/archipelago/history data structures and the exported helper API, with config-disabled stubs.
- Important symbols: capacity constants `QED_MAX_NUM_ISLES` and `QED_MAX_NUM_OOO_HISTORY_ENTRIES`; `struct qed_ooo_buffer`, `struct qed_ooo_isle`, `struct qed_ooo_archipelago`, `struct qed_ooo_history`, `struct qed_ooo_info`; left/right insertion selectors `QED_OOO_LEFT_BUF` / `QED_OOO_RIGHT_BUF`.
- Dependencies: basic Linux types/list support plus `qed.h` for shared types like `struct ooo_opaque`.
- Integration role: shared private header for OOO-enabled personalities. Callers use it to manage DMA-backed RX fragments and connection-local reordering state.
- Risks: disabled-config comments say `CONFIG_QED_ISCSI` even though the guard is `CONFIG_QED_OOO`, which is minor but confusing. The API is pointer-heavy and exposes internal lists directly, so misuse can easily corrupt list topology.
- Study notes: the stubs are complete no-ops or `NULL`/`-EINVAL`, making OOO support easy to compile out without changing call sites.
