# Research: sources/bpf-next/arch/mips/kernel/elf.c

Source group: `group-000786-6ece70396f32`
Grouped report: `Docs/researches/groups/group-000786-6ece70396f32_research.md`

## `sources/bpf-next/arch/mips/kernel/elf.c`
- Purpose: MIPS ELF loader policy for FP ABI mode selection, NaN personality, and executable-stack implied exec behavior.
- Important symbols: `mips_use_nan_legacy`, `mips_use_nan_2008`, `arch_elf_pt_proc`, `arch_check_elf`, `mips_set_personality_fp`, `mips_set_personality_nan`, `mips_elf_read_implies_exec`.
- Dependencies/integration: parses `PT_MIPS_ABIFLAGS`, ELF header flags, current CPU/FPU capabilities, and thread flags/FCR31 state during exec.
- Risks/study notes: this is ABI-policy code, not mere parsing. O32 FP64/FRE/FR0/FR1 compatibility rules are subtle, and interpreter/executable combinations are explicitly validated.
