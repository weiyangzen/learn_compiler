# Research: sources/bpf-next/mm/page_table_check.c

Source group: `group-004014-8806461145c3`
Grouped report: `Docs/researches/groups/group-004014-8806461145c3_research.md`

## `sources/bpf-next/mm/page_table_check.c`
- **Purpose:** Page-table integrity checker that tracks whether physical pages are mapped as anon vs file and enforces basic writable/UFFD-wp invariants.
- **Important symbols/config:** `page_table_check_ops` reserves `page_ext` storage containing `anon_map_count` and `file_map_count`; boot param `page_table_check=` toggles `page_table_check_disabled`; `page_table_check_set()` / `page_table_check_clear()` update counters; exported hooks `__page_table_check_pte_clear`, `__page_table_check_ptes_set`, `__page_table_check_pmds_set`, `__page_table_check_puds_set`, and `__page_table_check_zero()` are called from page-table manipulation paths.
- **Dependencies:** Uses `page_ext`, atomics, page-type helpers (`PageAnon`, `PageSlab`), leaf/swap entry helpers (`softleaf_*`), and user-accessibility predicates like `pte_user_accessible_page()`.
- **Integration role:** Acts as a low-level correctness tripwire for MM code that installs or removes mappings, especially to catch writable aliasing of anonymous pages and invalid swap/UFFD combinations.
- **Risks:** Uses `BUG_ON()` heavily, so violations are fatal; only tracks user-accessible mappings and ignores `init_mm`; the anon rule is strict: writable anon pages mapped more than once trigger failure.
- **Study notes:** The file/anon distinction is per physical page, not per VMA. The softleaf checks exist because some non-present entries cache writability, which must stay consistent with UFFD write-protect semantics.
