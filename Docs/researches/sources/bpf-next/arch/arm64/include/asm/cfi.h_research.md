# Research: sources/bpf-next/arch/arm64/include/asm/cfi.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/cfi.h`
Purpose: arm64-specific CFI hook surface for BPF call annotations. Key symbols: `__bpfcall` defined empty. Depends on consumers expecting the macro to exist; integration role is compatibility rather than logic. Risks/study: this file currently carries no enforcement by itself.
