# Research: sources/bpf-next/tools/perf/tests/shell/test_brstack.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/test_brstack.sh`
Architecture-aware branch-stack sampling suite. It gates on support for `--branch-filter any,save_type,u`, checks detailed expected user-space branch patterns in `perf test -w brstack`, verifies no kernel target addresses leak in user mode, adds ARM64-specific trap/ERET tests, validates kernel-only sampling, syscall branch types, and filter permutations (`any_call`, `call`, `cond`, `any_ret`). Dependencies are branch-stack sampling, test workloads, and sufficient privilege for kernel branches. Integration role is one of the strongest semantic tests for branch-stack decoding and filter enforcement. Risk: regex-heavy matching and architecture-specific allowances around KASLR bugs.
