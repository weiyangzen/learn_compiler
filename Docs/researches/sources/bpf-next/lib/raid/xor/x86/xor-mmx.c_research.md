# Research: sources/bpf-next/lib/raid/xor/x86/xor-mmx.c

Source group: `group-003980-9c5de18ae23e`
Grouped report: `Docs/researches/groups/group-003980-9c5de18ae23e_research.md`

## `sources/bpf-next/lib/raid/xor/x86/xor-mmx.c`
- Legacy x86 MMX backends: one tuned family for PII (`128`-byte loops) and one for P5 (`64`-byte loops), both exposed as separate templates.
- The file uses extensive inline asm macro generation, plus operand-limit workarounds in 5-source paths via dummy `asm("" : "+r"(p4), "+r"(p5))`. Study note: this code is highly compiler-era-specific and shows explicit accommodation for old GCC operand limits.
