# Research: sources/bpf-next/tools/perf/util/annotate.c

Source group: `group-004545-37a39ea70416`
Grouped report: `Docs/researches/groups/group-004545-37a39ea70416_research.md`

## `sources/bpf-next/tools/perf/util/annotate.c`
- Purpose/integration: Main perf annotation engine; manages disassembly-backed source views, sample/period histograms, IPC and branch-counter aggregation, typed-memory lookup per sample, config parsing, output formatting, and basic-block discovery.
- Important symbols/deps: major areas are `symbol__annotate{,2}()`, histogram accounting (`__symbol__inc_addr_samples`, `symbol__account_cycles`), rendering (`annotation_line__print`, `annotation_line__write`), data-type lookup glue (`hist_entry__get_data_type`, `annotate_get_insn_location`, `annotate_calc_pcrel`), and BFS basic-block search via `annotate_get_basic_blocks()`; depends broadly on UI, maps/symbols, debuginfo, events, branches, and arch helpers.
- Risks/study notes: `di_cache` is explicitly only safe in single-threaded use and guarded by `assert(perf_singlethreaded)`; operand extraction is generic but still strongly shaped by x86 syntax and special-cased powerpc/x86 segments; basic-block traversal has a FIXME for conditional-jump detection and currently treats non-`jmp` jumps as conditional.
