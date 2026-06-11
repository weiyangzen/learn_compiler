# Research: sources/bpf-next/tools/arch/arm64/include/uapi/asm/unistd.h

Source group: `group-004413-2e6f6781ebcf`
Grouped report: `Docs/researches/groups/group-004413-2e6f6781ebcf_research.md`

## `sources/bpf-next/tools/arch/arm64/include/uapi/asm/unistd.h`
- Purpose: arm64 syscall-feature selection header for tools builds.
- Important symbols and deps: `__ARCH_WANT_*` feature toggles, then inclusion of `asm-generic/unistd.h`.
- Integration/risk/study notes: mostly declarative; it shapes which generic syscall definitions are exposed rather than defining numbers locally.
