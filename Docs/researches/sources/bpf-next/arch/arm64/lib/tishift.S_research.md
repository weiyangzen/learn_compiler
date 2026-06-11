# Research: sources/bpf-next/arch/arm64/lib/tishift.S

Source group: `group-000742-05cf079dd9b4`
Grouped report: `Docs/researches/groups/group-000742-05cf079dd9b4_research.md`

## `sources/bpf-next/arch/arm64/lib/tishift.S`
Implements compiler runtime 128-bit shift helpers `__ashlti3`, `__ashrti3`, and `__lshrti3` using two 64-bit halves. Integration role is supporting generated code needing `ti` shifts without libgcc. Risks are edge cases around shifts `>= 64`, which are handled in dedicated branches worth checking if debugging compiler-rt style issues.
