# Research: sources/bpftool/src/token.c

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftool/src/token.c`
- Purpose: Implements `bpftool token show/list`, reading delegated BPF token policy from bpffs mount options.
- Important symbols/configuration: `sets[]` mapping mount-option keys to output headers, `has_delegate_options()`, `get_delegate_value()`, and `show_token_info_*()`.
- Dependencies/integration: Reads `/proc/mounts` via `mntent.h`; purely userspace parsing with shared JSON/plain output.
- Risks and study notes: Token values are parsed by destructive `strtok_r()` on duplicated mount option strings; output reflects mount options only, not dynamic kernel state beyond mounts.
