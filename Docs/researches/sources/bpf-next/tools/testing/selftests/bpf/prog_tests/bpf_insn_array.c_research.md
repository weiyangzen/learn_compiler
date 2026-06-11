# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_insn_array.c

Source group: `group-004578-bd51568a608a`
Grouped report: `Docs/researches/groups/group-004578-bd51568a608a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/bpf_insn_array.c`
- Purpose: tests instruction-array map translation behavior: mapping original instruction offsets to post-verifier/JIT-transformed offsets, plus usage restrictions.
- Important symbols: `__check_success()`, `check_one_to_one_mapping()`, `check_simple()`, `check_deletions()`, `check_blindness()`, `check_load_unfrozen_map()`, `check_no_map_reuse()`, `check_bpf_no_lookup()`.
- Dependencies/config: architecture-gated to `x86_64`, `powerpc`, or `aarch64`; uses raw `bpf_prog_load` with `fd_array` load opts, `bpf_map_freeze()`, and sysctl writes to `/proc/sys/net/core/bpf_jit_harden`.
- Integration role: validates kernel-side bookkeeping for `struct bpf_insn_array_value.{orig_off,xlated_off}` under instruction insertion, deletion, and JIT hardening “blinding”.
- Risks/study notes: mutating `bpf_jit_harden` is invasive and privileged; cleanup restores the old value but failure paths matter. This file also documents hard restrictions: frozen maps only, single-program ownership, and no BPF-side lookup use of insn-array maps.
