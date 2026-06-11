# Research: sources/bpf-next/arch/arm64/Kbuild

Source group: `group-000719-eafda8c6c35e`
Grouped report: `Docs/researches/groups/group-000719-eafda8c6c35e_research.md`

## `sources/bpf-next/arch/arm64/Kbuild`
- Top-level ARM64 subdirectory build manifest: always builds `kernel/`, `mm/`, `net/`; conditionally includes `kvm/`, `xen/`, `hyperv/`, and `crypto/`; also disables branch profiling in subdirs when `CONFIG_TRACE_BRANCH_PROFILING`.
- Integration is purely build-system routing, but the `DISABLE_BRANCH_PROFILING` flag is noteworthy because it affects noinstr safety across ARM64 code generation.
