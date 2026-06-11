# Research: sources/bpf-next/arch/x86/include/asm/desc_defs.h

Source group: `group-000913-20dfaf474985`
Grouped report: `Docs/researches/groups/group-000913-20dfaf474985_research.md`

## `sources/bpf-next/arch/x86/include/asm/desc_defs.h`
- Purpose: low-level structures and flag constants for segment descriptors, gate descriptors, and descriptor pointers.
- Important symbols: `_DESC_*` flag families, `DESC_*` presets, `struct desc_struct`, `GDT_ENTRY_INIT`, `struct ldttss_desc`, `struct idt_bits`, `struct gate_struct`, `gate_offset()`, `struct desc_ptr`, `BOOT_IDT_ENTRIES`, `AR_*`.
- Dependencies/integration: foundational layout header used by descriptor manipulation code and assembly.
- Risks/study notes: packed structure layouts are architectural ABI; any mismatch would break hardware interpretation and assembly offsets.
