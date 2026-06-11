# Research: sources/bpf-next/include/linux/random.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/random.h`
Primary kernel RNG consumer/provider API, covering entropy injection, random byte/integer extraction, init/wait hooks, and optional VM fork notifications. The most important inline logic is the uniformly distributed `get_random_u32_below()/above()/inclusive()` helpers using reciprocal multiplication and rejection sampling; risks are misuse before RNG initialization and invalid constant arguments caught by `BUILD_BUG_ON_MSG`.
