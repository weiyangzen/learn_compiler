# Research: sources/binutils-gdb/gdb/syscalls/linux-defaults.xml.in

Source group: `group-000362-f685b737a6ae`
Grouped report: `Docs/researches/groups/group-000362-f685b737a6ae_research.md`

## `sources/binutils-gdb/gdb/syscalls/linux-defaults.xml.in`
Central Linux defaults map from syscall `name` to semantic `groups`, explicitly commented as generated from strace sources. The schema differs slightly: root is `<syscalls_defaults>` rather than `<syscalls_info>`, and entries omit numbers, making this a reusable classification layer across architectures. It depends on syscall naming consistency across all Linux per-arch tables and on the strace-derived taxonomy. Integration-wise, this is the clearest visible bridge explaining where `groups` in generated Linux `.xml` files come from. Risks are name mismatches for arch-specific spellings (`newfstatat` vs `fstatat64`, legacy prefixes like `bsd43_`, `osf_`, `svr4_`) and incomplete coverage for newly added syscalls, which would silently drop categorization even if numbering exists.
