# Research: sources/bpf-next/arch/powerpc/include/asm/feature-fixups.h

Source group: `group-000812-1943efdbb649`
Grouped report: `Docs/researches/groups/group-000812-1943efdbb649_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/feature-fixups.h`
- Purpose: assembler/C macro framework for emitting alternative instruction sequences and fixup tables keyed to CPU, MMU, firmware, and mitigation features.
- Important symbols: `FTR_ENTRY_LONG`, `FTR_ENTRY_OFFSET`, `BEGIN_*_FTR_SECTION`, `FTR_SECTION_ELSE`, `ALT_*_FTR_SECTION_END`, `CHECK_ALT_SIZE`, mitigation fixup section macros like `STF_ENTRY_BARRIER_FIXUP_SECTION`, `RFI_FLUSH_FIXUP_SECTION`, `NOSPEC_BARRIER_FIXUP_SECTION`.
- Dependencies/integration: relies on section layout and later runtime patching via `apply_feature_fixups()`, `update_mmu_feature_fixups()`, `setup_feature_keys()`. C helpers generate inline asm strings with `ASM_FTR_IF*` macros.
- Risks/study notes: section entries store relative offsets, not absolute pointers, to support vDSO/shared use. Else-path size must not exceed primary path; clang gets a distinct `.org` workaround.
