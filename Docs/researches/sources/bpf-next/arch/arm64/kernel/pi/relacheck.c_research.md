# Research: sources/bpf-next/arch/arm64/kernel/pi/relacheck.c

Source group: `group-000733-15550d47eb07`
Grouped report: `Docs/researches/groups/group-000733-15550d47eb07_research.md`

## `sources/bpf-next/arch/arm64/kernel/pi/relacheck.c`
Purpose: host-side ELF postprocessor that scans RELA sections in a produced image and forbids `R_AARCH64_ABS64` relocations in early PI data, except converting them to `R_AARCH64_PREL64` in `.rodata.prel64` sections. Key symbols: `swab_elf*()` helpers, global mapped ELF pointers, and `main()`. Dependencies: userspace ELF headers/syscalls and AArch64 relocation constants. Integration: build-time guardrail for the pre-relocation binary model enforced by `pi.h` PREL64 helpers. Risks/study notes: tool mmap-opens the file writable and unlinks it on violation; only ABS64 is handled, so other forbidden relocation classes must already be filtered elsewhere.
