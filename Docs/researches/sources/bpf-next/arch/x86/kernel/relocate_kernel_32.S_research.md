# Research: sources/bpf-next/arch/x86/kernel/relocate_kernel_32.S

Source group: `group-000931-b7b7fbdb50d4`
Grouped report: `Docs/researches/groups/group-000931-b7b7fbdb50d4_research.md`

## `sources/bpf-next/arch/x86/kernel/relocate_kernel_32.S`
- Purpose: 32-bit kexec relocation stub that copies/swaps pages into place and optionally preserves execution context for kexec jump.
- Important symbols/config: `relocate_kernel`, `identity_mapped`, `virtual_mapped`, `swap_pages`, control-page data layout (`ESP`, `CR0`, `CR3`, `CR4`, `CP_*` macros). The code must remain PIC and return with a plain `ret`.
- Dependencies/integration: depends on `struct kimage` page-list encoding (`destination`, `indirection`, `done`, `source` bits), trampoline/control pages, and caller-provided `cpu_has_pae` / `preserve_context`.
- Risks: extremely ABI-sensitive assembly. It disables paging protections, rebuilds stack/state manually, and self-relocates; any layout mismatch with the C-side control page contract is fatal.
- Study notes: understand the two phases: switch to identity mapping and copy pages, then either jump into the new kernel or restore old context after a kexec jump return.
