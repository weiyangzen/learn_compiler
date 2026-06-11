# Research: sources/bpf-next/lib/extable.c

Source group: `group-003969-4b80db46995d`
Grouped report: `Docs/researches/groups/group-003969-4b80db46995d_research.md`

## `sources/bpf-next/lib/extable.c`
- Purpose: common exception-table sort/search helpers for kernel and modules.
- Important symbols/config: `ex_to_insn()` abstracts absolute vs relative table entries; `sort_extable()` sorts by faulting instruction; `search_extable()` does binary search; `trim_init_extable()` drops module init-only entries under `CONFIG_MODULES`.
- Dependencies/integration: depends on `sort()`, `bsearch()`, `within_module_init()`, and optional arch hook `swap_ex_entry_fixup` when exception table entries are relative.
- Risks/study notes: correctness depends on tables being sorted before search, and the relative-entry swap logic is delicate because it must preserve relocation deltas when elements move.
