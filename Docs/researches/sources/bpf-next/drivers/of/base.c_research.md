# Research: sources/bpf-next/drivers/of/base.c

Source group: `group-002939-02b4062927b4`
Grouped report: `Docs/researches/groups/group-002939-02b4062927b4_research.md`

## `sources/bpf-next/drivers/of/base.c`
Primary device-tree core for node/property lookup, compatibility matching, path traversal, phandle parsing, alias management, and in-place property mutation. Important state includes global roots (`of_root`, `of_chosen`, `of_aliases`, `of_stdout`), locking (`of_mutex`, `devtree_lock`), the phandle cache, and helpers like `of_find_*()`, `of_match_node()`, `of_parse_phandle_with_args*()`, `of_alias_scan()`, and property add/remove/update functions. Risks/study notes: reads use raw-spinlocked traversal while mutations use `of_mutex` and preserve removed properties in `deadprops` to avoid dangling value pointers, and missing `#address-cells`/`#size-cells` falls back to defaults with warnings.
