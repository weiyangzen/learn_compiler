# Research: sources/bpf-next/arch/arm64/kernel/hibernate-asm.S

Source group: `group-000732-2e5630910e6e`
Grouped report: `Docs/researches/groups/group-000732-2e5630910e6e_research.md`

## `sources/bpf-next/arch/arm64/kernel/hibernate-asm.S`
Purpose: self-contained resume stub that runs from a safe page, restores the hibernation image, switches TTBRs, cleans caches, and tail-calls back into restored kernel resume code. Important symbols are `swsusp_arch_suspend_exit` and its use of `break_before_make_ttbr_switch`, `copy_page`, and `HIBERN_PBE_*` offsets. Dependencies are minimal by design: only assembler macros and constants that remain valid while overwriting the kernel image. Integration role: this is the low-level execution engine behind `swsusp_arch_resume()` in C. Risks are extreme: this code executes while rewriting executable memory, cannot safely call normal functions, and must maintain coherency for text and user-executable mappings. Study notes: pay attention to the two TTBR1 switches and the PoU/PoC cleaning rationale in comments.
