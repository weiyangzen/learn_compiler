# Research: sources/bpftool/.github/workflows/static-build.yaml

Source group: `group-004682-959d840fa78a`
Grouped report: `Docs/researches/groups/group-004682-959d840fa78a_research.md`

## `sources/bpftool/.github/workflows/static-build.yaml`
Dedicated CI workflow for a static LLVM-based bpftool build on Ubuntu 22.04. It downloads a prebuilt LLVM 15 toolchain, builds with `EXTRA_LDFLAGS=-static`, and verifies `Usage`, `.llvm` feature presence, and static linkage.

This is narrower than `build.yaml` and acts as a focused regression guard for static toolchain packaging. Risk: pinned external LLVM release URL/version is a single point of failure.
