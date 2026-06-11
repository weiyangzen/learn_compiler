# Research: sources/bpf-next/include/asm-generic/bug.h

Source group: `group-003712-5975078febf7`
Grouped report: `Docs/researches/groups/group-003712-5975078febf7_research.md`

## `sources/bpf-next/include/asm-generic/bug.h`
- Purpose: generic BUG/WARN infrastructure, bug table metadata, and fallback diagnostics.
- Key symbols/config: `BUGFLAG_*`, `struct bug_entry`, `BUG()`, `BUG_ON()`, `WARN_ON()`, `WARN()`, `WARN_*_ONCE`; behavior heavily gated by `CONFIG_BUG`, `CONFIG_GENERIC_BUG`, verbose options, and arch hooks like `__WARN_FLAGS`.
- Dependencies/integration: depends on compiler helpers, instrumentation guards, `panic`, `printk`, `once_lite`, taint constants, and optional arch-defined warn machinery.
- Risks/study notes: semantics differ materially between `CONFIG_BUG=y/n`; macros are for internal kernel invariants, not user-input validation, and misuse can escalate recoverable issues into panics or taints.
