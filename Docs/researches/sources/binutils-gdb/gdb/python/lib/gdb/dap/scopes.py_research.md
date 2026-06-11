# Research: sources/binutils-gdb/gdb/python/lib/gdb/dap/scopes.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/dap/scopes.py`
- Purpose: serves DAP `scopes`, creating reusable argument/local/register/global/return-value scope references per frame.
- Important symbols/config: `frame_to_scope` caches scopes per DAP frame ID; `symbol_value` normalizes synthetic vs direct symbol values and selects the frame to get language-sensitive behavior; `_FinishScopeReference` exposes `_last_return_value` from a prior `finish`.
- Dependencies/integration/risks: integrates `.frames`, `.globalvars`, `.varref`, `.sources`, and `gdb.events.cont`; `has_return_value` is hard-coded to `frameId == 0`, so it assumes the top frame gets the finish value, and cached scopes survive until the inferior resumes.
