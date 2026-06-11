# Research: sources/bpf-next/security/apparmor/file.c

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/file.c`
Purpose: mediates filesystem path access, link operations, open-file revalidation, and inherited file cleanup.

Important symbols/configuration: `aa_audit_file()` is the common file audit path; `aa_lookup_condperms()` and `aa_str_perms()` map DFA states to conditional permissions; `aa_path_perm()` checks pathname-based access; `aa_file_perm()` revalidates already-open files against cached `aa_file_ctx`; `aa_inherit_files()` replaces unauthorized inherited FDs with `aa_null`.

Dependencies/integration: ties together labels, profiles, path rendering, DFA-based file policy, unix-socket special cases, file security blobs, and the `.null` device built by `apparmorfs.c`.

Risks: correctness depends on cache invalidation and subset checks (`__aa_subj_label_is_cached`, unix peer revalidation); link mediation is pairwise and stateful; deleted/delegated paths and socket-backed files take special branches.

Study notes: separate the pathname path (`aa_path_perm`) from the open-file revalidation path (`aa_file_perm`); `profile_path_link()` shows the paired-DFA encoding for hardlink mediation.
