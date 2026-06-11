# Research: sources/bpf-next/arch/powerpc/include/asm/cpu_has_feature.h

Source group: `group-000811-272027942795`
Grouped report: `Docs/researches/groups/group-000811-272027942795_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/cpu_has_feature.h`
Purpose: feature-test API for kernel CPU capability bits, with optional jump-label acceleration. It separates early-boot checks from runtime static-branch checks.
Key symbols/config: `early_cpu_has_feature()`, `cpu_has_feature()`, `CPU_FTRS_ALWAYS`, `CPU_FTRS_POSSIBLE`, `cpu_feature_keys[]`, `CONFIG_JUMP_LABEL_FEATURE_CHECKS`.
Integration/risk/study: Callers must pass compile-time single-bit constants; the code enforces this with `BUILD_BUG_ON`. The distinction between early and post-init feature checking is important in boot and exception code.
