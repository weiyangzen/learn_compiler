# Research: sources/bpf-next/lib/raid6/unroll.awk

Source group: `group-003981-4eead9a23caf`
Grouped report: `Docs/researches/groups/group-003981-4eead9a23caf_research.md`

## `sources/bpf-next/lib/raid6/unroll.awk`
- Purpose: tiny code-generation filter for `.uc` templates used by RAID-6 backends/tests.
- Important behavior: lines containing `$$` are repeated `N` times with `$$ -> 0..N-1`; `$# -> N`; `$* -> $`.
- Dependencies/config: requires `-vN=n` on the awk command line.
- Integration role: generates manually unrolled C sources such as `int{1,2,4,...}.c`, `neon{1,2,4,8}.c`, `altivec*`, `vpermxor*`.
- Risks: purely textual substitution, so templates must be carefully authored to avoid accidental replacements or syntactic breakage.
- Study notes: this is the source of the repeated `$$` idiom seen in architecture templates; output stability depends entirely on template discipline.
