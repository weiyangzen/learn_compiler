# Research: sources/bpf-next/tools/perf/util/cs-etm-decoder/cs-etm-decoder.c

Source group: `group-004548-aaa4cb547993`
Grouped report: `Docs/researches/groups/group-004548-aaa4cb547993_research.md`

## `sources/bpf-next/tools/perf/util/cs-etm-decoder/cs-etm-decoder.c`
- Purpose: OpenCSD-backed ETM/PTM/ETE decoder wrapper that turns raw trace bytes into perf packet queues or textual packet dumps.
- Important symbols/config: `struct cs_etm_decoder`; creation/destruction `cs_etm_decoder__new/free`; `cs_etm_decoder__process_data_block`; reset and memory callbacks; protocol-specific config generation for ETMv3/ETMv4/ETE; packet buffering for ranges, discontinuities, exceptions, timestamps, and PE context.
- Dependencies: OpenCSD C API, CoreSight PMU trace ID masks, perf `cs_etm_queue` / `cs_etm_packet_queue`, Linux list/zalloc helpers, and decoder-side time conversion helpers from `cs-etm.h`.
- Integration role: the main streaming decode engine between AUX trace bytes and perf’s higher-level synthesized instruction/timestamp model. It also supports a print-only mode for diagnostic packet dumping.
- Risks: timestamp synthesis is heuristic (`INSTR_PER_NS = 10`) and intentionally approximate; queue overflow returns WAIT/fatal states that callers must honor; protocol selection is manual and unsupported protocols fail hard; correctness depends on matching trace metadata to the created OpenCSD decoder.
- Study notes: `prev_return` preserves OpenCSD backpressure state across calls. `cs_etm_decoder__do_hard_timestamp` and `__do_soft_timestamp` are key for understanding how perf timestamps instruction ranges without per-instruction hardware timestamps.
