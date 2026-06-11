# Research: sources/bpf-next/tools/perf/util/auxtrace.c

Source group: `group-004546-f1285e6392cc`
Grouped report: `Docs/researches/groups/group-004546-f1285e6392cc_research.md`

## `sources/bpf-next/tools/perf/util/auxtrace.c`
- Purpose: generic AUX area tracing runtime for perf. It handles AUX mmap setup/readout, queueing/indexing of AUX buffers, heap-based time ordering, common itrace option parsing, auxtrace-type dispatch, auxtrace error formatting, and address-filter parsing.
- Important symbols: `auxtrace_synth_id_range_start()`, queue APIs (`auxtrace_queues__*`), heap APIs (`auxtrace_heap__*`), mmap readers (`auxtrace_mmap__read*`), auxtrace info dispatch in `perf_event__process_auxtrace_info()`, itrace parser `itrace_do_parse_synth_opts()`, and address-filter resolver `auxtrace_parse_filters()`.
- Dependencies: central glue for perf’s decoders (`intel-pt`, `intel-bts`, `cs-etm`, `arm-spe`, `hisi-ptt`, `s390-cpumsf`, `powerpc-vpadtl`), plus evlist/evsel/session/PMU/symbol/DSO infrastructure and kernel ABI types.
- Integration role: every AUX decoder plugs into the `struct auxtrace` callback table defined in `auxtrace.h`; this file provides the shared transport, buffering, option handling, and event-dispatch scaffolding.
- Risks: `auxtrace_queues__grow()` replaces `queues->queue_array` with a new allocation but does not visibly free the old array, so growth appears to leak the old container; address-filter resolution touches live system state (`/proc/kallsyms`, DSO symbol tables), so behavior depends on permissions and symbol availability; 32-bit compat AUX head/tail handling is careful but still constrained by >4GiB monotonic counters.
- Study notes: read in layers: `auxtrace.h` contracts first, then queue/buffer flow, then mmap readout, then itrace option parsing. The address-filter subsystem is logically separate from trace transport and can be studied independently.
