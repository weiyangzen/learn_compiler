# Research: sources/bpf-next/arch/s390/boot/startup.c

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/boot/startup.c`
- Purpose: main s390 decompressor/boot orchestration: parses environment, detects platform features, computes memory layout, relocates/deploys kernel, builds page tables, applies relocations/alternatives, and jumps into decompressed kernel.
- Important symbols: preserved bootdata for VM layout, vmalloc/modules/vmemmap ranges, NX masks, TOD state, `oldmem_data`; detection helpers `detect_machine_type()`, `detect_diag288()`, `detect_diag9c()`, `detect_facilities()`, `cmma_init()`; layout helpers `setup_ident_map_size()`, `setup_kernel_memory_layout()`, `setup_vmalloc_size()`; relocation helpers `kaslr_adjust_relocs()`, `kaslr_adjust_got()`, `kaslr_adjust_vmlinux_info()`.
- Dependencies/integration: coordinates nearly every boot module: IPL report, SCLP, UV, physmem, KASLR RNG, `setup_vmem()`, alternatives, stack protector, lowcore handoff. The linker-provided `vmlinux_info` ABI is critical for offsets/sizes.
- Risks/study notes: ordering is deliberate and documented, especially around clearing `.bss`, reloc fixups, page-table setup, and bootdata copy. Several paths disable KASLR automatically for crash dump or stand-alone dump. Physical and virtual KASLR offsets are coupled so large-page mappings stay valid.
