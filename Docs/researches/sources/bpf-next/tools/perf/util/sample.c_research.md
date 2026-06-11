# Research: sources/bpf-next/tools/perf/util/sample.c

Source group: `group-004559-97d2c7a5bfa4`
Grouped report: `Docs/researches/groups/group-004559-97d2c7a5bfa4_research.md`

## `sources/bpf-next/tools/perf/util/sample.c`
- Purpose: initializes/cleans `perf_sample` instances, lazily allocates register dumps, and fetches sampled instruction bytes from target memory with architecture-aware max lengths.
- Important symbols: `perf_sample__init()`, `perf_sample__exit()`, `perf_sample__user_regs()`, `perf_sample__intr_regs()`, `elf_machine_max_instruction_length()`, `perf_sample__fetch_insn()`.
- Dependencies/config: sample/thread/machine APIs, x86 instruction decoder, elf machine IDs, `thread__memcpy()` and `thread__e_machine()`.
- Integration role: low-level lifetime and decoding helper for the central `perf_sample` abstraction used across event parsing/reporting/scripting.
- Risks: `perf_sample__init(all=false)` only partially initializes fields and assumes caller preserves rest correctly; instruction fetch length is heuristic per architecture and only refined on x86; allocation failures are logged but return nullable structs.
- Study notes: merged callchains are owned by `perf_sample` only when `merged_callchain` is true; register dump structs cache decoded register values for repeated access.
