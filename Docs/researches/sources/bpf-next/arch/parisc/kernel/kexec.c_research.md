# Research: sources/bpf-next/arch/parisc/kernel/kexec.c

Source group: `group-000803-713d0744f79e`
Grouped report: `Docs/researches/groups/group-000803-713d0744f79e_research.md`

## `sources/bpf-next/arch/parisc/kernel/kexec.c`
- Purpose: machine-specific kexec transition code for normal reboot into a new kernel image.
- Important symbols/config: `machine_shutdown()` stops secondary CPUs; `machine_kexec()` maps `image->control_code_page` at `FIX_TEXT_KEXEC`, copies `relocate_new_kernel`, patches embedded offsets for cmdline/initrd/free-mem, flushes caches/TLBs, disables interrupts, then jumps to the relocation stub; 64-bit builds synthesize an `Elf64_Fdesc` to call code via a function descriptor.
- Dependencies: depends on fixmap support, `relocate_new_kernel` binary blob layout and offset symbols, `PAGE0->mem_free`, and generic kexec `struct kimage`.
- Integration role: final arch handoff from a live kernel into the relocation trampoline that boots the replacement kernel.
- Risks/study notes: `machine_kexec_cleanup()` and `machine_crash_shutdown()` are empty; correctness depends on the relocation blob matching the patched offset symbols exactly; on 64-bit PA-RISC the function-descriptor calling convention matters even for temporary copied code.
