# Research: sources/bpf-next/arch/powerpc/boot/cuboot.h

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/cuboot.h`
Purpose: cuboot public interface and convenience macro. Key symbols: `cuboot_init()` declaration and `CUBOOT_INIT()` macro copying `bd_t` from `r3` then calling `cuboot_init()`. Dependencies: local static `bd` variable must exist in each user file. Role: centralizes old-U-Boot calling convention handling. Risks/study: macro hides register usage and copies raw firmware memory without validation.
