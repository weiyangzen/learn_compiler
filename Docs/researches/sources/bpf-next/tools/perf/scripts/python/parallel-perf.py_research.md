# Research: sources/bpf-next/tools/perf/scripts/python/parallel-perf.py

Source group: `group-004537-52e621a93d80`
Grouped report: `Docs/researches/groups/group-004537-52e621a93d80_research.md`

## `sources/bpf-next/tools/perf/scripts/python/parallel-perf.py`
- Purpose: runs a `perf script` command in parallel by splitting work across CPUs and/or time ranges, with special Intel PT logic to balance trace density.
- Important symbols/config: `Work` manages subprocess lifecycle and per-job output directories; `OptPos` parses/removes perf options; `CPUTimeRange` and `SplitTimeRangesByTraceDataDensity()` derive balanced intervals from `--itrace=qqi` sampling; `ParallelPerf` owns CLI validation and orchestration.
- Dependencies/integration: shells out to `perf script --header-only` and additional `perf script` probes, writes `cmd.txt` / `out.txt` / `err.txt`, and optionally pipes output through another command.
- Risks/study notes: parsing assumes specific `perf script` line formats, especially CPU in leading `[N]`; many helpers use custom string parsing instead of `argparse`/structured APIs; `Work.Command()` builds an unused quoted copy and writes the unquoted joined command, so recorded commands may not be shell-safe.
