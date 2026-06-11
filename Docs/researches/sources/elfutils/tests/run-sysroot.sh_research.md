# Research: sources/elfutils/tests/run-sysroot.sh

Source group: `group-004730-a8730a550c19`
Grouped report: `Docs/researches/groups/group-004730-a8730a550c19_research.md`

## `sources/elfutils/tests/run-sysroot.sh`
Purpose: tests `stack --core --sysroot` symbolization against a tarred sysroot/core fixture, including an absolute-symlink escape scenario. Important symbols/configuration are bash-only `mktemp -d`, `trap`, `sed -i` frame normalization, `libc_has_openat2_resolve_in_root`, and `kernel_has_openat2_resolve_in_root` gating for the symlink-hardening path. Integration role is end-to-end verification that `stack` resolves binaries and debuginfo relative to sysroot safely; risks are kernel/libc feature dependence and output normalization that assumes optional `.gnu_debugdata` frames appear only in fixed positions.
