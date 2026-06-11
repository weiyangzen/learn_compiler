# Research: sources/bpf-next/fs/hfsplus/options.c

Source group: `group-003592-b8f080ba6191`
Grouped report: `Docs/researches/groups/group-003592-b8f080ba6191_research.md`

## `sources/bpf-next/fs/hfsplus/options.c`
- Mount/reconfigure option parser and mount-option printer for HFS+.
- Important symbols/config: `hfs_param_spec[]`, `hfsplus_fill_defaults()`, `hfsplus_parse_param()`, `hfsplus_show_options()`. Supported options include `creator`, `type`, `umask`, `uid`, `gid`, `part`, `session`, `nls`, `decompose`, `barrier`, and `force`.
- Dependencies/integration: built on `fs_context`/`fs_parser`; writes into `struct hfsplus_sb_info` flags and fields consumed later by mount, unicode conversion, partition lookup, and writeback behavior.
- Risks/study notes: only `force` is honored during reconfigure; `fsparam_flag_no` means `nodecompose`/`nobarrier` semantics come from negation handling, so the naming is easy to misread; `creator`/`type` require exactly 4 bytes and are copied raw into `u32` storage.
