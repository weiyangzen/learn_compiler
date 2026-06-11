# Research: sources/bpftrace/scripts/check_kernel_features.sh

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/scripts/check_kernel_features.sh`
- Purpose: Checks a kernel config for required BPF/ftrace/kprobe/uprobes/debugfs options.
- Important symbols/configuration: `check_opt()` and the fixed list of `CONFIG_*` requirements.
- Dependencies/integration: Standalone diagnostic script.
- Risks and study notes: Uses `zgrep` against either plain config files or `/proc/config.gz`; only `=y` is accepted, not modules.
