# Research: sources/bpf-next/security/apparmor/lib.c

Source group: `group-004193-0152c605ff24`
Grouped report: `Docs/researches/groups/group-004193-0152c605ff24_research.md`

## `sources/bpf-next/security/apparmor/lib.c`
- Purpose: shared utility layer for debug/audit parameter parsing, string-table management, counted strings, permission-string rendering, generic permission auditing, and base policy object initialization.
- Important symbols: `aa_parse_debug_params`, `aa_print_debug_params`, `aa_resize_str_table`, `skipn_spaces`, `aa_splitn_fqname`, `aa_str_alloc`, `aa_perm_mask_to_str`, `aa_audit_perm_mask`, `aa_apply_modes_to_perms`, `aa_check_perms`, `aa_policy_init`.
- Configuration surface: `debug_values_table` maps sysfs/module parameter tokens to internal debug bitmasks; `nullperms` and `allperms` are global baseline permission structs used across the module.
- Dependencies: audit infrastructure, permission structures (`aa_perms`), policy/profile mode macros, and label matching via `aa_label_match`.
- Integration role: many files depend on this for parsing `:ns:profile` syntax, allocating counted strings used by labels/policies, and converting raw computed permissions into final allow/deny/audit results.
- Risks: `aa_check_perms` encodes subtle semantics for complain/kill/hide/quiet behavior; callers must apply mode modifiers before invoking it. `aa_splitn_fqname` tolerates namespace-only strings, which affects label/profile parsing.
- Study notes: treat `aa_apply_modes_to_perms` + `aa_check_perms` as the common “final authorization gate”; the counted-string API is part of AppArmor’s shared memory ownership pattern.
