# Research: sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-transform.sh

Source group: `group-004663-bfe726ab3b5c`
Grouped report: `Docs/researches/groups/group-004663-bfe726ab3b5c_research.md`

## `sources/bpf-next/tools/testing/selftests/rcutorture/bin/kvm-transform.sh`
- Purpose: rewrites a stored `qemu-cmd` file for reuse with a different kernel image, console log path, duration, jitter dir, and optional bootargs overrides.
- Important symbols: generated awk script replaces `-serial`, `-kernel`, edits `*.shutdown_secs=`, rewrites `TORTURE_JITTER_*` comments, and removes old boot params shadowed by new ones.
- Dependencies/integration: used by `kvm-again.sh` and remote flows.
- Risks/study notes: assumes the QEMU command is on one line and filenames contain no whitespace; bootarg replacement is token-based.
