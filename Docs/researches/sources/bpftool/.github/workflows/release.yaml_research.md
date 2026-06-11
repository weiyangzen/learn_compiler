# Research: sources/bpftool/.github/workflows/release.yaml

Source group: `group-004682-959d840fa78a`
Grouped report: `Docs/researches/groups/group-004682-959d840fa78a_research.md`

## `sources/bpftool/.github/workflows/release.yaml`
Tag/manual-dispatch release workflow that validates tags, builds static bpftool binaries for `amd64` and `arm64`, uploads artifacts, packages source with submodules, and drafts a GitHub release. Builds use a pinned LLVM 15 binary distribution, native static build on amd64, and QEMU+Docker emulated build for arm64.

Integration role is official release artifact generation. Risks/study notes: many hardcoded external dependencies (LLVM URL, Ubuntu 22.04, Docker/QEMU, artifact action versions), manual dispatch requires the tag already exist, and static-link success is part of the contract via `ldd` “not a dynamic executable” checks.
