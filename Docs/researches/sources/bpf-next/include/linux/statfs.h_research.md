# Research: sources/bpf-next/include/linux/statfs.h

Source group: `group-003815-81e2694e776b`
Grouped report: `Docs/researches/groups/group-003815-81e2694e776b_research.md`

## `sources/bpf-next/include/linux/statfs.h`
- Purpose / key symbols / deps: kernel-side filesystem stat definitions. Declares `struct kstatfs`, mount-flag constants `ST_*`, `vfs_get_fsid()`, and helper conversions `u64_to_fsid()` and `uuid_to_fsid()`.
- Integration / risks / study notes: notable here is that `ST_VALID` shares a value with `MS_REMOUNT` but is semantically different, as the comment warns. Risks are endianness assumptions in `uuid_to_fsid()` and conflating kernel `kstatfs` with user ABI forms.
