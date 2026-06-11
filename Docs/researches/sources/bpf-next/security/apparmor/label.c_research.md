# Research: sources/bpf-next/security/apparmor/label.c

Source group: `group-004193-0152c605ff24`
Grouped report: `Docs/researches/groups/group-004193-0152c605ff24_research.md`

## `sources/bpf-next/security/apparmor/label.c`
- Purpose: core `aa_label` lifecycle and algorithms for AppArmor’s compound-label model. It owns proxy indirection, reference counting, labelset RB-tree membership, merge/subset operations, string formatting, parsing, and stale-label refresh.
- Important symbols: `aa_alloc_proxy`, `__aa_proxy_redirect`, `aa_vec_unique`, `aa_label_alloc`, `aa_label_insert`, `aa_label_merge`, `aa_label_match`, `aa_label_strn_parse`, `aa_label_snxprint`, `aa_update_label_name`, `__aa_labelset_update_subtree`.
- Data/ordering model: labels are sorted canonical vectors of `aa_profile *`; `profile_cmp`/`vec_cmp` define tree/set ordering across namespace level and hierarchical names. Compound labels live in `aa_labelset.root` RB trees guarded by `ls->lock`.
- Dependencies: heavy coupling to namespace/profile code (`labels_ns`, `aa_get_newest_profile`, `aa_label_remove`, `ns_unconfined`), DFA matching (`aa_dfa_match*`, `aa_lookup_perms`), secid allocation, audit/seq output, and text parsing helpers from `lib.c`/policy lookup.
- Integration role: this is the identity layer used by tasks, files, sockets, secids, and policy transitions. Other subsystems rely on stable label equality, replacement redirection via proxies, and string serialization/parsing for procfs/audit/socket peer contexts.
- Risks: dense RCU/refcount interplay; stale label replacement must preserve proxy semantics; tree replacement assumes ordering equivalence; parse/merge paths can collapse to a single profile after dedup; lock discipline is strict (`ns->lock`, labelset rwlock, RCU callbacks).
- Study notes: follow the lifecycle `alloc/init -> insert/find/merge -> stale redirect -> destroy/free`; pay attention to `proxy` as the stable identity handle, distinct from replaceable `label`; the permission match path first tries whole-compound DFA matching, then component-wise accumulation.
