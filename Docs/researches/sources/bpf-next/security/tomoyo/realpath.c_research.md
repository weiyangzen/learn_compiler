# Research: sources/bpf-next/security/tomoyo/realpath.c

Source group: `group-004205-6618e3b7a08a`
Grouped report: `Docs/researches/groups/group-004205-6618e3b7a08a_research.md`

## `sources/bpf-next/security/tomoyo/realpath.c`
Provides path canonicalization and escaping utilities used by TOMOYO policy and audit code. Important symbols are `tomoyo_encode2`/`tomoyo_encode` for octal escaping, `tomoyo_realpath_from_path`, and helpers that choose absolute vs local naming (`d_absolute_path`, `dentry_path_raw`, procfs/self rewriting, filesystem/device prefixes); dependencies are VFS path helpers, procfs namespace APIs, and `tomoyo_warn_oom`. Integration role is to turn kernel dentries/paths into stable policy strings; risks/study notes: repeated buffer growth loop, special handling for non-rename filesystems and pseudo-files (`d_dname`), and encoded output is allocation-backed so callers must free.
