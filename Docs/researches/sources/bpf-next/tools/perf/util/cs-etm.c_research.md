# Research: sources/bpf-next/tools/perf/util/cs-etm.c

Source group: `group-004549-20d1e98525b2`
Grouped report: `Docs/researches/groups/group-004549-20d1e98525b2_research.md`

## `sources/bpf-next/tools/perf/util/cs-etm.c`
- Purpose: main `perf` CoreSight ETM/ETE auxtrace reader/decoder. It parses AUXTRACE metadata, maps trace IDs to CPUs/threads, creates OpenCSD decoders, walks trace packets, and synthesizes `PERF_RECORD_SAMPLE` branch/instruction events.
- Important symbols/config:
  - `struct cs_etm_auxtrace` is the session-global state: queue set, synth options, metadata, TSC conversion, decoding mode flags (`timeless_decoding`, `per_thread_decoding`, `snapshot_mode`, `has_virtual_ts`).
  - `struct cs_etm_queue` is per perf auxtrace queue/buffer state; `traceid_list` maps trace IDs to metadata and `traceid_queues` holds per-trace-channel packet/thread state.
  - `struct cs_etm_traceid_queue` tracks current/previous packets, branch-stack ring buffers, thread/EL state, and the event staging buffer for one trace channel.
  - `cs_etm__process_auxtrace_info_full()` is the entrypoint that parses metadata, configures timestamps, queues AUX fragments, scans `PERF_RECORD_AUX_OUTPUT_HW_ID`, and creates decoders.
  - `cs_etm__process_timestamped_queues()` vs `cs_etm__process_timeless_queues()` implement the two major decode modes.
  - `cs_etm__synth_instruction_sample()` / `cs_etm__synth_branch_sample()` convert decoded packets into perf samples.
- Dependencies:
  - Heavy integration with perf util types: `perf_session`, `auxtrace_queues`, `evsel`, `thread`, `machine`, `map/dso/symbol`, `ordered_events`, `synthetic-events`.
  - Decoder backend via `cs-etm-decoder` / OpenCSD APIs and CoreSight PMU metadata/register definitions from kernel headers.
  - Uses `perf_data` file access and auxtrace index scanning to split AUX buffers by `PERF_RECORD_AUX`.
- Integration role: this is the glue between raw CoreSight trace bytes in `perf.data` and higher-level perf reporting. It also supports branch stack synthesis, instruction-period sampling, timestamp conversion, guest/host map selection, and per-thread/per-cpu trace routing.
- Risks:
  - Many mode combinations (`timeless`, `per_thread`, formatted/unformatted, HW_ID versioning, virtual timestamps) make control flow complex and easy to regress.
  - Trace ID / sink ID linking is correctness-critical; mismatches can silently misattribute packets if assumptions drift.
  - Memory reads for decode (`cs_etm__mem_access`) depend on DSOs/symbol maps being available; missing debug data degrades decode quality.
  - Exception and syscall classification relies on ISA-specific instruction fetch/inspection, which is subtle and architecture-specific.
- Study notes:
  - Start with `cs_etm__process_auxtrace_info_full()`, then follow queue setup, AUX fragment queueing, trace-ID mapping, decoder creation, and finally the timestamped/timeless decode loops.
  - Packet lifecycle matters: flags are set before packet swapping, and `prev_packet` often drives sample generation.
  - Header version 2 behavior is important: metadata may contain legacy IDs, but `AUX_OUTPUT_HW_ID` can override them.
