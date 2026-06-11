# Research: sources/bpf-next/arch/powerpc/kernel/ucall.S

Source group: `group-000826-3b58d526b068`
Grouped report: `Docs/researches/groups/group-000826-3b58d526b068_research.md`

## `sources/bpf-next/arch/powerpc/kernel/ucall.S`
- Purpose: minimal ultravisor call wrapper.
- Important symbols/config: exported `ucall_norets` issues `sc 2` then returns with status in `r3`.
- Integration/risk/study notes: ABI surface is tiny and assembly-only; caller must understand ultravisor convention and return semantics. No argument marshalling or error translation happens here.
