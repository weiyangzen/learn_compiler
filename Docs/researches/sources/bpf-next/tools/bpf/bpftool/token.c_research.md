# Research: sources/bpf-next/tools/bpf/bpftool/token.c

Source group: `group-004417-432078b6e5b9`
Grouped report: `Docs/researches/groups/group-004417-432078b6e5b9_research.md`

## `sources/bpf-next/tools/bpf/bpftool/token.c`
- Purpose: `bpftool token show/list` implementation that reports delegated bpffs mount options relevant to BPF token permissions.
- Important symbols: `sets[]` mapping output headers to mount option keys, `has_delegate_options()`, `get_delegate_value()`, `show_token_info_*()`, `show_token_info()`.
- Dependencies/integration: reads `/proc/mounts` via `mntent` and formats either plain text or JSON. It does not query kernel BPF APIs directly; it interprets mount metadata.
- Risks/study notes: parsing mutates duplicated option strings with `strtok_r`, so callers must duplicate input as done here. Behavior is limited to mount options present in `/proc/mounts`; no deeper validation of token semantics occurs.
