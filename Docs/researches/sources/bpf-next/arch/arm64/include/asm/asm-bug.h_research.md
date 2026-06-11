# Research: sources/bpf-next/arch/arm64/include/asm/asm-bug.h

Source group: `group-000726-90fa31c69e2e`
Grouped report: `Docs/researches/groups/group-000726-90fa31c69e2e_research.md`

## `sources/bpf-next/arch/arm64/include/asm/asm-bug.h`
- Purpose: Assembly-side BUG/WARN support, including optional verbose bug table entries.
- Important symbols/config: `ASM_BUG_FLAGS`, `ASM_BUG`, `ARCH_WARN_ASM`, and internal `__BUG_ENTRY*` macros. Dependencies include `BUG_BRK_IMM` and `CONFIG_GENERIC_BUG`/`CONFIG_DEBUG_BUGVERBOSE`. Risks/study notes: emitted metadata format changes with config, so assembly callers should treat these macros as opaque ABI generators rather than manually reproducing sections.
