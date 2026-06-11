# Research: sources/bpf-next/arch/parisc/kernel/vdso64/vdso64.lds.S

Source group: `group-000806-f1c836cc48e1`
Grouped report: `Docs/researches/groups/group-000806-f1c836cc48e1_research.md`

## `sources/bpf-next/arch/parisc/kernel/vdso64/vdso64.lds.S`
- Purpose: linker script for the 64-bit PA-RISC vDSO shared object. It fixes ELF format/arch, sets the vDSO load base from `VDSO_LBASE`, lays out text-only/RO sections, defines program headers, and constrains exported ABI symbols through `VERSION`.
- Important symbols/config: `OUTPUT_FORMAT("elf64-hppa-linux")`, `OUTPUT_ARCH(hppa:hppa2.0w)`, `ENTRY(_start)`, `PHDRS { text/note/dynamic/eh_frame_hdr }`, and exported symbols `__kernel_sigtramp_rt64`, `__kernel_restart_syscall64`, `__vdso_gettimeofday`, `__vdso_clock_gettime`. Risk/study notes: `.data`/`.bss` are explicitly discarded, so the vDSO must stay stateless; ABI surface is linker-script enforced, so symbol name changes are user-visible breakage.
