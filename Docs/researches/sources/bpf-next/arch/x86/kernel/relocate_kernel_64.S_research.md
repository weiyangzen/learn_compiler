# Research: sources/bpf-next/arch/x86/kernel/relocate_kernel_64.S

Source group: `group-000931-b7b7fbdb50d4`
Grouped report: `Docs/researches/groups/group-000931-b7b7fbdb50d4_research.md`

## `sources/bpf-next/arch/x86/kernel/relocate_kernel_64.S`
- Purpose: 64-bit kexec relocation/control stub with support for context preservation, cache incoherency handling, and built-in serial/debug exception helpers.
- Important symbols/config: `relocate_kernel`, `identity_mapped`, `virtual_mapped`, `swap_pages`; saved globals `saved_rsp/saved_cr*`, `kexec_pa_*`, `kexec_debug_*`; debug helpers `pr_char_*`, `kexec_debug_exc_vectors`, `exc_handler`. Flags use `RELOC_KERNEL_*`.
- Dependencies/integration: relies on copied `.text..relocate_kernel`/`.data..relocate_kernel` sections in the control page, identity-mapped page tables, optional TDX/MCE/LA57 handling, and a specific indirection page encoding shared with kexec core.
- Risks: mixes paging/CR/GDT/IDT/CET/LASS manipulation with optional return-to-old-kernel semantics. The debug exception path is bespoke and only minimally recovers from `INT3`.
- Study notes: compared with the 32-bit stub, this version carries much more machine-state normalization and optional debug instrumentation.
