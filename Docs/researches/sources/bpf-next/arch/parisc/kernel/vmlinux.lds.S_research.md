# Research: sources/bpf-next/arch/parisc/kernel/vmlinux.lds.S

Source group: `group-000806-f1c836cc48e1`
Grouped report: `Docs/researches/groups/group-000806-f1c836cc48e1_research.md`

## `sources/bpf-next/arch/parisc/kernel/vmlinux.lds.S`
- Purpose: top-level PA-RISC kernel linker script. It selects 32/64-bit ELF format, orders init/text/rodata/data/bss/percpu/unwind regions, places special PA-RISC sections like `.opd/.plt/.dlt`, and discards dynamic-linker sections for static kernel images.
- Important symbols/config: `BSS_FIRST_SECTIONS`, `RO_EXCEPTION_TABLE_ALIGN`, `ENTRY(parisc_kernel_start)`, `KERNEL_BINARY_TEXT_START`, `__init_begin/__init_end`, `_text/_etext/_sdata/_edata/_end`, and 64-bit `__gp` placement before `RO_DATA()`. Risk/study notes: layout is ABI/toolchain-sensitive; comments note a binutils workaround for emitted dynamic sections, and 64-bit GP/opd placement is especially architecture-specific.
