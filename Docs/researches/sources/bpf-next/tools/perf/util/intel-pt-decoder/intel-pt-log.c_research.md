# Research: sources/bpf-next/tools/perf/util/intel-pt-decoder/intel-pt-log.c

Source group: `group-004554-4ddbee2190d5`
Grouped report: `Docs/researches/groups/group-004554-4ddbee2190d5_research.md`

## `sources/bpf-next/tools/perf/util/intel-pt-decoder/intel-pt-log.c`
- Purpose: optional debug logging backend for PT decoding, including packet/instruction dumps and on-error ring-buffered capture.
- Important symbols: global logging state (`intel_pt_enable_logging`), `struct log_buf`, and APIs `intel_pt_log_enable/disable`, `intel_pt_log_set_name`, `intel_pt_log_dump_buf`, plus internal `__intel_pt_log_*` emitters.
- Dependencies: stdio, `fopencookie`, Linux helpers, packet/instruction description helpers.
- Integration role: used by decoder macros to emit human-readable PT trace/debug output either directly or into a bounded circular buffer that can be dumped later.
- Risks: global mutable state is process-wide and not thread-safe; `strncpy` + `strcat` truncation logic is simple; ring-buffer dump intentionally drops partial first line after wrap.
- Study notes: the cookie-backed buffer is the nontrivial part; useful when studying decoder diagnostics.
