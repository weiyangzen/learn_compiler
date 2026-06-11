# Research: sources/bpf-next/security/apparmor/policy.c

Source group: `group-004193-0152c605ff24`
Grouped report: `Docs/researches/groups/group-004193-0152c605ff24_research.md`

## `sources/bpf-next/security/apparmor/policy.c`
- Purpose: profile and policy object lifecycle, hierarchy lookup, null/learning profile creation, policy capability checks, and bulk replace/remove operations for loaded policy.
- Important symbols: `aa_alloc_profile`, `aa_free_profile`, `aa_compute_profile_mediates`, `aa_lookupn_profile`, `aa_fqlookupn_profile`, `aa_alloc_null`, `aa_new_learning_profile`, `aa_may_manage_policy`, `aa_replace_profiles`, `aa_remove_profiles`.
- Dependencies: namespace management (`policy_ns.c`), label insertion/replacement/update (`label.c`), DFA/policy DB objects (`match.c`, `policy_compat.c`), file-system interface hooks (`__aafs_*`), capability mediation, serialized policy unpacking (`aa_unpack`).
- Integration role: this is the control plane for loading, replacing, organizing, and deleting AppArmor profiles. It bridges userspace policy blobs into live namespace/profile/label structures.
- Risks: replacement is atomic at the namespace-lock level but involves multiple moving parts: rawdata dedup, placeholder ancestors, rename handling, label replacement, and subtree stale-label updates. Mismanaging parent pointers or proxy/name sharing would break live task/profile transitions.
- Study notes: read `aa_replace_profiles` as the main workflow: unpack, normalize namespace, validate replacements, create missing ancestors/fs entries, install/replace, then call `__aa_labelset_update_subtree`.
