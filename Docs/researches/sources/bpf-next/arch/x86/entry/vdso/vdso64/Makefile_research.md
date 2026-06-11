# Research: sources/bpf-next/arch/x86/entry/vdso/vdso64/Makefile

Source group: `group-000906-6d6cd1bf233f`
Grouped report: `Docs/researches/groups/group-000906-6d6cd1bf233f_research.md`

## `sources/bpf-next/arch/x86/entry/vdso/vdso64/Makefile`
- Purpose and key symbols: build recipe for 64-bit and optional x32 vDSO images; object list includes note/time/getcpu/getrandom/ChaCha and optional SGX, with conversion rules from 64-bit `.o` to x32 ELF objects.
- Dependencies, integration, risks, study notes: depends on the shared vDSO make fragment and `objcopy -O elf32-x86-64` for x32; interesting study point is that x32 vDSO uses 64-bit code but x32 object format to reach 64-bit data.
