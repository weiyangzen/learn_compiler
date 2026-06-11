# Research: sources/bpf-next/tools/testing/selftests/bpf/bench.h

Source group: `group-004575-ab065153c9b9`
Grouped report: `Docs/researches/groups/group-004575-ab065153c9b9_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/bench.h`
- Purpose/role: public interface for the benchmark framework and shared result/stat structures.
- Key symbols/deps/risks: defines `struct env`, `struct bench_res`, `struct bench`, `struct cpu_set`, plus reporting helper prototypes and `atomic_*` wrappers. Study note: this is the contract every `benchs/*.c` file implements against.
