# Research: sources/bpf-next/arch/mips/kernel/vmlinux.lds.S

Source group: `group-000790-b869ddd318a1`
Grouped report: `Docs/researches/groups/group-000790-b869ddd318a1_research.md`

## `sources/bpf-next/arch/mips/kernel/vmlinux.lds.S`
- Purpose: linker script for MIPS kernel image layout, segment headers, section ordering, init/exit retention, relocation table space, appended DTB support, and debug/discard rules.
- Important symbols/config: `OUTPUT_ARCH(mips)`, `ENTRY(kernel_entry)`, `PHDRS`, `LINKER_LOAD_ADDRESS`, `_text/_etext/_sdata/_edata/__init_begin/__init_end/_end`, `BSS_FIRST_SECTIONS`; config branches for `CONFIG_BOOT_ELF64`, `CONFIG_RELOCATABLE`, `CONFIG_MIPS_ELF_APPENDED_DTB`, `CONFIG_MIPS_RAW_APPENDED_DTB`, `CONFIG_SMP`.
- Dependencies/integration: includes `asm-generic/vmlinux.lds.h` and MIPS asm offsets/thread info headers; shapes final kernel ELF program headers and memory layout consumed by boot/runtime tooling.
- Risks/study notes: `.bss..swapper_pg_dir` 64K alignment is deliberate; small-data sections and relocation table padding are ABI/tooling-sensitive. Any section move can break boot assumptions, exception tables, or relocs tooling.
