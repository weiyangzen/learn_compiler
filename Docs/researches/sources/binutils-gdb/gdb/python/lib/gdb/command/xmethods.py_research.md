# Research: sources/binutils-gdb/gdb/python/lib/gdb/command/xmethods.py

Source group: `group-000340-0c649aa5a24e`
Grouped report: `Docs/researches/groups/group-000340-0c649aa5a24e_research.md`

## `sources/binutils-gdb/gdb/python/lib/gdb/command/xmethods.py`
- Purpose: implements `info/enable/disable xmethod` for matcher registries and optionally individual methods managed by a matcher.
- Important symbols/config: `parse_xm_command_args` accepts `locus` plus `matcher;xmethod`; `get_global_method_matchers` / `get_method_matchers_in_loci` collect matching registries; `set_xm_status1` toggles matcher `.enabled` or per-method `.enabled` depending on whether a method regex was supplied.
- Dependencies/integration/risks: uses `gdb.xmethods`, `progspace.xmethods`, `objfile.xmethods`, and `gdb.Style("filename")`; per-method toggling assumes `matcher.methods` exists and that matcher `match` implementations respect method `.enabled`, which is convention rather than enforced here.
