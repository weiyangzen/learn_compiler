# Research: sources/bpf-next/tools/memory-model/scripts/cmplitmushist.sh

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/memory-model/scripts/cmplitmushist.sh`
Core comparator for historical `.out` vs `.out.new` files. `comparetest()` classifies differences into unknown macro, timeout, exact match, matching `Observation` line, missing `Observation`, matching qualitative result, or changed result; counters are summarized on stderr and only changed results fail the script. Integration role: semantic diff layer that intentionally ignores timing/pagefault noise and partially tolerates equivalent outputs. Risks/study notes: generated shell via `sed` and sourcing temp scripts is brittle; comparison semantics depend heavily on exact output strings like `Observation`, timeout status `124`, and macro error text.
