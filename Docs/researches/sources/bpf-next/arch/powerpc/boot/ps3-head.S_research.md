# Research: sources/bpf-next/arch/powerpc/boot/ps3-head.S

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/ps3-head.S`
Purpose: PS3 first-stage reset overlay and kernel reset-vector placeholder. Key symbols: `__system_reset_overlay`, `__system_reset_kernel`, `_zimage_start`; fixed 512-byte layout constraints. Dependencies: PPC64 assembly, build script copying these regions into ROM image offsets. Role: switches to 32-bit mode, parks the secondary thread, branches primary to the wrapper, and reserves a kernel reset-vector copy region. Risks/study: layout size is ABI-critical; comments document the exact copy semantics.
