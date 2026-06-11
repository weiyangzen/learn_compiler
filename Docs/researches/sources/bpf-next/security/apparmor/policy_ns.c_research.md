# Research: sources/bpf-next/security/apparmor/policy_ns.c

Source group: `group-004193-0152c605ff24`
Grouped report: `Docs/researches/groups/group-004193-0152c605ff24_research.md`

## `sources/bpf-next/security/apparmor/policy_ns.c`
- Purpose: AppArmor policy namespace lifecycle, visibility rules, root/kernel namespace bootstrap, namespace lookup/creation/removal, and teardown behavior.
- Important symbols: global `kernel_t`, `root_ns`, `aa_hidden_ns_name`; functions `aa_ns_visible`, `aa_ns_name`, `aa_prepare_ns`, `__aa_find_or_create_ns`, `__aa_remove_ns`, `aa_alloc_root_ns`, `aa_free_root_ns`.
- Dependencies: policy/profile allocation from `policy.c`, label redirection from `label.c`, credential helpers, and AAFS namespace directory management.
- Integration role: provides the namespace container around profiles and labelsets. Visibility rules here feed label formatting/matching and policy admin/view authorization elsewhere.
- Risks: namespace destruction must coordinate profiles, sub-namespaces, labelset teardown, and proxy redirection of `unconfined` labels to parent/root. Lock ordering uses nested namespace mutexes by level.
- Study notes: `alloc_ns()` creates a namespace plus its built-in `unconfined` profile; `aa_alloc_root_ns()` additionally creates `kernel_t`. Visibility is simple ancestry-based logic, and hidden namespaces stringify as `"---"`.
