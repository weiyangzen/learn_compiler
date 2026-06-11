# Research: sources/bpf-next/arch/x86/realmode/rmpiggy.S

Source group: `group-000954-806edfc4eb51`
Grouped report: `Docs/researches/groups/group-000954-806edfc4eb51_research.md`

## `sources/bpf-next/arch/x86/realmode/rmpiggy.S`
Purpose: embeds the generated `realmode.bin` and `realmode.relocs` as kernel init-data symbols. Important symbols: `real_mode_blob`, `real_mode_blob_end`, `real_mode_relocs`. Integration role: transport object consumed by `init.c` at runtime. Risks/study notes: build-path coupling is strict; incorrect artifact generation breaks all realmode relocation.
