# Research: sources/bpf-next/arch/arm64/include/asm/el2_setup.h

Source group: `group-000727-8a5d3c44d6c5`
Grouped report: `Docs/researches/groups/group-000727-8a5d3c44d6c5_research.md`

## `sources/bpf-next/arch/arm64/include/asm/el2_setup.h`
Purpose: assembly macros to initialize/finalize EL2 state for kernel/KVM environments. Key symbols: `init_el2_hcr`, `init_el2_state`, `finalise_el2_state`, plus many sub-macros for timers, debug, GICv3/v5, FGT/FGT2, SVE/SME/GCS/MPAM setup. Depends on many sysreg encodings, feature fields, and whether code is NVHE or not; integrates into early EL2 bring-up. Risks/study: this is heavily feature-probed and full of architectural corner cases like VHE-only detection, trap disablement, and override-aware finalization.
