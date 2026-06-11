# Research: sources/bpf-next/security/apparmor/include/lib.h

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/include/lib.h`
Purpose: common utilities, debug/assert infrastructure, shared policy/name helpers, and label-building macros.

Important symbols/configuration: `AA_DEBUG`, `AA_BUG`, `AA_ERROR`; `aa_common_ref`/`enum reftype`; path mediation helper `path_mediated_fs()`; shared `aa_policy` structure; `fn_label_build()` and `fn_label_build_in_scope()` macros.

Dependencies/integration: used across filesystem, policy, label, and transition code.

Risks: the label-build macros are powerful but opaque; they allocate vectors, merge profiles, and propagate `ERR_PTR`/`NULL` differently.

Study notes: `aa_common_ref` is the type-erased refcount object stored in `inode->i_private` by apparmorfs.
