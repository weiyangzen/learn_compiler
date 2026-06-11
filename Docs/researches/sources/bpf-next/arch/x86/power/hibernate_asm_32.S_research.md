# Research: sources/bpf-next/arch/x86/power/hibernate_asm_32.S

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/power/hibernate_asm_32.S`
32-bit suspend/restore assembly: saves GP registers/flags and CR3 on suspend, switches to temp page tables, copies page-backup entries (`restore_pblist`), and jumps into the image kernel’s `restore_registers`. Integration is tight with `saved_context`, `restore_cr3`, and the C-side hibernation flow. Risk is explicit in comments: no stack/non-nosave reliance during the copy loop.
