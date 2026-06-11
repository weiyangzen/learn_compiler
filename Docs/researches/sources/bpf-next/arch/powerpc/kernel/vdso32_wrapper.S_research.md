# Research: sources/bpf-next/arch/powerpc/kernel/vdso32_wrapper.S

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/vdso32_wrapper.S`
- Purpose: embeds the built `vdso32.so.dbg` blob into the kernel image.
- Important symbols/config: defines page-aligned `vdso32_start`/`vdso32_end` in `.data..ro_after_init` and uses `.incbin`.
- Integration/risk/study notes: `vdso.c` maps pages from this blob into user processes. The wrapper makes the generated ELF a first-class kernel binary asset.
