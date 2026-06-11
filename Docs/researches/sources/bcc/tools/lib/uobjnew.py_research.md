# Research: sources/bcc/tools/lib/uobjnew.py

Source group: `group-000080-ef043ae8fb10`
Grouped report: `Docs/researches/groups/group-000080-ef043ae8fb10_research.md`

## `sources/bcc/tools/lib/uobjnew.py`
- Purpose: summarizes object allocations in C/Java/Ruby/Tcl, grouped by size or type/class.
- Important symbols/config: `key_t` is either `size` for C or `name[50]` for managed runtimes; `val_t` accumulates `total_size` and `num_allocs`; language-specific code paths read USDT args or `malloc` size.
- Dependencies/integration: uses USDT for Java/Ruby/Tcl and a libc `malloc` uprobe for C; shell wrappers like `javaobjnew.sh` front this file.
- Risks/study notes: Ruby object allocations only know size for a few probe types (`string/hash/array`) and generic object creation counts objects without bytes; printed `key.name` is a raw char array and may need decode handling in practice.
