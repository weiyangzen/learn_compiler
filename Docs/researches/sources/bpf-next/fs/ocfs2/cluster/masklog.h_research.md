# Research: sources/bpf-next/fs/ocfs2/cluster/masklog.h

Source group: `group-003639-fbb249368102`
Grouped report: `Docs/researches/groups/group-003639-fbb249368102_research.md`

## `sources/bpf-next/fs/ocfs2/cluster/masklog.h`
Defines all logging mask bits, storage representation for mask words, the fast-path logging macros, and helper wrappers like `mlog_errno()` and `mlog_bug_on_msg()`. Important configuration is `CONFIG_OCFS2_DEBUG_MASKLOG`, which collapses non-error logging away at compile time, plus the requirement that new bits must match `masklog.c`’s attribute table. It is included almost everywhere in the cluster stack, so it shapes observability and some error-reporting behavior; the main risk is that bit layout and dual-word helpers differ on 32-bit vs 64-bit builds. Study notes: the comments explain why the bit layout is performance-shaped rather than purely semantic.
