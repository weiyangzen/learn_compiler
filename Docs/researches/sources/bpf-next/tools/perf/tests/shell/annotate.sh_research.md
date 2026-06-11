# Research: sources/bpf-next/tools/perf/tests/shell/annotate.sh

Source group: `group-004539-607b8e830a2a`
Grouped report: `Docs/researches/groups/group-004539-607b8e830a2a_research.md`

## `sources/bpf-next/tools/perf/tests/shell/annotate.sh`
- Purpose: basic `perf annotate` regression test for file and pipe input.
- Important symbols/config: records `perf test -w noploop`, checks annotated output contains symbol `noploop` and disassembly lines matching `disasm_regex`, then repeats with explicit symbol filtering and forced external disassembler via `--objdump=objdump`.
- Dependencies/integration: uses `lib/perf_has_symbol.sh` to skip if the workload symbol is unavailable.
- Risks/study notes: format matching is intentionally loose but still tied to annotate/stdout formatting and symbol availability.
