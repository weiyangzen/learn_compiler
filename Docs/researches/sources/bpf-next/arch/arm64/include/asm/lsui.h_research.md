# Research: sources/bpf-next/arch/arm64/include/asm/lsui.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/lsui.h`
- Purpose: analogous helper layer for LSUI-enabled atomics/operations when configured.
- Key symbols/config: `__LSUI_PREAMBLE`; `__lsui_llsc_body()` selects `__lsui_*` vs `__llsc_*` only when `CONFIG_ARM64_LSUI` and `ARM64_HAS_LSUI` are active.
- Integration/risk/study: depends on alternative patching and CPU caps; the main point is that LSUI support is optional at both build and runtime.
