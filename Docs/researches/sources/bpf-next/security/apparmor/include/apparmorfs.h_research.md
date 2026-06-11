# Research: sources/bpf-next/security/apparmor/include/apparmorfs.h

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/include/apparmorfs.h`
Purpose: public definitions for the AppArmor filesystem layers.

Important symbols/configuration: `aa_sfs_entry` describes static `securityfs` nodes; `AA_SFS_FILE_*` and `AA_SFS_DIR` macros build feature trees; enum indexes define `ns->dents[]`, `profile->dents[]`, and raw-data layout.

Dependencies/integration: used by `apparmorfs.c` and by feature tables in other modules such as capabilities/resources/network.

Risks: the dent-array index enums are structural ABI for internal tree construction; changes must stay synchronized with users in `policy.h`, `policy_ns.h`, and raw-data code.

Study notes: the macros make the static feature tree declarative; dynamic policy-tree nodes use the dent index macros like `ns_subload()` and `prof_dir()`.
