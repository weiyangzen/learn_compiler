# Research: sources/bpf-next/arch/arm64/kernel/pi/idreg-override.c

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/pi/idreg-override.c`
Purpose: early command-line/FDT-driven CPU feature override framework for PI boot code. Important symbols are descriptor tables `mmfr0/mmfr1/mmfr2/pfr0/pfr1/isar1/isar2/smfr0/sw_features`, parser helpers `match_options()`, `__parse_cmdline()`, `init_feature_override()`, and alias table entries like `arm64.nosve`, `nokaslr`, `kvm_arm.mode=nvhe`. Dependencies include PREL64 position-independent references, ID register override globals, FDT `/chosen/bootargs`, and boot-status information such as EL2/VHE state. Integration role: it resolves boot-time feature-disabling policy before later cpufeature logic runs. Risks are intentionally narrow parsing (single hex digit fields), fragile filtered-out encoding convention (`val` all-ones with mask cleared), and subtle interactions where disabling one feature also forces related overrides (SVE/SME). Study notes: alias expansion is recursive but only for a small fixed vocabulary.
