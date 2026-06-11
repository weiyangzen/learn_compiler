# Research: sources/bpftrace/.github/workflows/ci.yml

Source group: `group-004686-f86e637e0e7d`
Grouped report: `Docs/researches/groups/group-004686-f86e637e0e7d_research.md`

## `sources/bpftrace/.github/workflows/ci.yml`
- Purpose: Main matrix CI for formatting, multi-LLVM build/test, fuzzing, sanitizer, VM-kernel, and AOT scenarios.
- Important symbols/configuration: Large `matrix.env`, `continue-on-error: true` on `build_test`, KVM config action, module loading, `./.github/include/ci.py`.
- Dependencies/integration: Central workflow tying together Nix, KVM, vmtest, test scripts, and matrix env vars consumed by `ci.py`.
- Risks and study notes: Some test suites are selectively filtered/disabled per matrix entry; `continue-on-error` means failures need explicit inspection.
