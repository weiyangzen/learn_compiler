# Research: sources/bpf-next/arch/arm64/kernel/relocate_kernel.S

Source group: `group-000733-15550d47eb07`
Grouped report: `Docs/researches/groups/group-000733-15550d47eb07_research.md`

## `sources/bpf-next/arch/arm64/kernel/relocate_kernel.S`
Purpose: second-stage kexec relocation stub that can run from preserved memory, copy destination pages, switch mappings, disable the MMU, and jump into the new kernel at EL1 or via EL2 soft restart. Key symbols/macros: `arm64_relocate_new_kernel`, `turn_off_mmu`, loop labels processing `kimage` indirection/source/destination entries, and final `hvc`/`br` transfer. Dependencies: `struct kimage` field offsets, cache/TLB/MMU helper macros, and kexec conventions. Integration: critical boot-transition code that must be self-contained between start/end symbols because old-kernel memory may be overwritten during relocation. Risks/study notes: any data/code dependency outside the marked section would be unsafe; the list-walk encoding and cache maintenance order are central to correctness.
