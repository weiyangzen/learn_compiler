# Research: sources/bpf-next/tools/memory-model/scripts/judgelitmus.sh

Source group: `group-004431-51fcb0b10e34`
Grouped report: `Docs/researches/groups/group-004431-51fcb0b10e34_research.md`

## `sources/bpf-next/tools/memory-model/scripts/judgelitmus.sh`
Primary verifier for one `.litmus` output file. It resolves the expected output file name based on `LKMM_HW_MAP_FILE`, extracts predicted outcome from `* Result:` or falls back to LKMM `Observation` for hardware mode, cross-checks data-race markers, classifies timeout/unknown macro/verification-error cases, then validates `Observation` against expected `DEADLOCK`/`Never`/`Sometimes`/`Always` semantics with some forgiven cases for hardware and modeled data races. Integration role: semantic oracle for all higher-level runners. Risks/study notes: output parsing is regex-fragile, hardware mode deliberately weakens strictness, and it mutates `.out` files by appending `!!!`/`---` annotations.
