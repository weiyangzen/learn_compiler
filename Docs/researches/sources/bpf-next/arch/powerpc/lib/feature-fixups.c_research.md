# Research: sources/bpf-next/arch/powerpc/lib/feature-fixups.c

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/lib/feature-fixups.c`
Runtime engine for applying CPU/MMU/firmware/security fixups to kernel text, plus multiple mitigation-specific patch passes and extensive selftests under `CONFIG_FTR_FIXUP_SELFTEST`. Core concepts are `struct fixup_entry`, address reconstruction via negative offsets, branch translation in `patch_alt_instruction()`, bulk patchers like `do_feature_fixups*()`, and mitigation patch flows for STF/L1D/barrier-nospec/RFI/BTB. Integration is boot-time feature specialization and later MMU/security updates using `stop_machine()`, static keys, and text patching; the high-risk areas are branch relocation, alternative-length constraints, and the carefully documented patch ordering when branches are patched in or out of interrupt entry/exit sequences.
