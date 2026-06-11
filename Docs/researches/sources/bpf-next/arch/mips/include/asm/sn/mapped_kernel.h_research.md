# Research: sources/bpf-next/arch/mips/include/asm/sn/mapped_kernel.h

Source group: `group-000784-e89c51c8c4ed`
Grouped report: `Docs/researches/groups/group-000784-e89c51c8c4ed_research.md`

## `sources/bpf-next/arch/mips/include/asm/sn/mapped_kernel.h`
- Purpose: address-translation helpers for mapped-kernel builds where RO and RW kernel segments are virtually separated but loaded contiguously.
- Important symbols/configuration: `CONFIG_MAPPED_KERNEL` changes the physical conversion formulas; helpers map RO/RW kernel virtual addresses to physical and K0 addresses using `hub_data(n)->kern_vars`.
- Integration: used by low-level boot/relocation code that must translate compile-time virtual addresses back to actual node-local physical placements.
- Risks/study notes: the 16 MiB RW offset is baked into the arithmetic and must match linker-script behavior exactly. This header is tightly coupled to kernel image layout.
