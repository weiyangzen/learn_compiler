# Research: sources/bpf-next/arch/arm/kernel/relocate_kernel.S

Source group: `group-000695-db9b3eb7c4b0`
Grouped report: `Docs/researches/groups/group-000695-db9b3eb7c4b0_research.md`

## `sources/bpf-next/arch/arm/kernel/relocate_kernel.S`
- Purpose: relocation stub copied into the kexec control page to move segments and jump to the new kernel.
- Important symbols/config: `relocate_new_kernel`, metadata block at `relocate_new_kernel_end`, exported `relocate_new_kernel_size`.
- Dependencies: `struct kexec_relocate_data` field offsets from `asm-offsets.h`, kexec indirection page encoding bits.
- Integration role: runs after `machine_kexec()` copies it into safe memory, walks source/destination/indirection markers, copies pages, and branches to the new kernel with `(r0=0, r1=mach_type, r2=atags/dtb)`.
- Risks: pure assembly page copier with marker-bit protocol; wrong metadata layout or cache state would be fatal.
- Study notes: crashdump mode skips relocation entirely when no indirection page is supplied.
