# Research: sources/bpf-next/arch/arm64/include/asm/sysreg.h

Source group: `group-000729-8d3c872ce2cd`
Grouped report: `Docs/researches/groups/group-000729-8d3c872ce2cd_research.md`

## `sources/bpf-next/arch/arm64/include/asm/sysreg.h`
Purpose: foundational system-register/instruction encoding header. It defines system-register encodings, `mrs/msr` helpers (including synthetic `*_s` accessors), PSTATE modifiers, enormous sets of register/opcode constants, TLBI/AT/GIC/PIE/POE/GCS/SCTLR/MAIR field definitions, and helper macros like `sysreg_clear_set()`. Integration: nearly every low-level arm64 subsystem depends on it; risks are encoding/endian correctness, alternative-sensitive special cases (`write_sysreg_hcr`, `read_sysreg_par`), and the sheer breadth of shared constants that must stay aligned with the architecture.
