# Research: sources/bpf-next/arch/x86/power/hibernate_asm_64.S

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/power/hibernate_asm_64.S`
64-bit counterpart to the hibernation assembly path, preserving full pt-regs state, switching CR3/CR4 safely, copying page-backup entries with `rep movsq`, and returning into the restored kernel’s `restore_registers`. It depends on `saved_context` layout offsets and the relocated restore stub. Study note: TLB/global-page handling is explicit around CR4.PGE toggling.
