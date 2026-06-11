# Research: sources/bpf-next/scripts/min-tool-version.sh

Source group: `group-004190-4a5c1eb63455`
Grouped report: `Docs/researches/groups/group-004190-4a5c1eb63455_research.md`

## `sources/bpf-next/scripts/min-tool-version.sh`
Tiny policy script that emits minimum supported versions for build tools (`binutils`, `gcc`, `llvm`, `rustc`, `bindgen`) with ARCH/SRCARCH special cases. It is consumed by other version-check helpers, so it is effectively central configuration; the main risk is silent policy skew if callers or documentation are updated independently.
