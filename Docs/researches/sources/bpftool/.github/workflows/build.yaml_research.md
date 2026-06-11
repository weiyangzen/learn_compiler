# Research: sources/bpftool/.github/workflows/build.yaml

Source group: `group-004682-959d840fa78a`
Grouped report: `Docs/researches/groups/group-004682-959d840fa78a_research.md`

## `sources/bpftool/.github/workflows/build.yaml`
Primary bpftool CI build workflow for pull requests touching docs/include/libbpf/src and pushes to `main`. It tests multiple build modes on Ubuntu 22.04 and 24.04: default LLVM disassembler, explicit `LLVM=1`, fallback to `libbfd`, static build, and docs generation, with feature assertions via `bpftool -p version | jq`.

Important dependencies are pinned action SHAs, Ubuntu apt packages, preinstalled clang/LLVM with `update-alternatives`, and runtime smoke tests of the produced binary. Risks: strong distro/version assumptions, hardcoded special-case static linking for Ubuntu 24.04, and CI validates presence of `.llvm`/`.skeletons` or `.libbfd` feature flags as part of ABI/build expectations.
