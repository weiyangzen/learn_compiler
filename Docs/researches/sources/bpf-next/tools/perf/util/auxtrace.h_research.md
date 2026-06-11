# Research: sources/bpf-next/tools/perf/util/auxtrace.h

Source group: `group-004546-f1285e6392cc`
Grouped report: `Docs/researches/groups/group-004546-f1285e6392cc_research.md`

## `sources/bpf-next/tools/perf/util/auxtrace.h`
- Purpose: declares the AUX trace framework types, callback contracts, queue/buffer/mmap structures, synth options, and helper APIs shared by all AUX decoders.
- Important symbols: `struct itrace_synth_opts`, `struct auxtrace`, `struct auxtrace_buffer`, `struct auxtrace_queue`, `struct auxtrace_queues`, `struct auxtrace_heap`, `struct auxtrace_mmap`, `struct auxtrace_record`, `struct addr_filter`, and the `enum auxtrace_type`.
- Configuration/dependencies: exposes user-facing itrace behavior (`branches`, `instructions`, `flc`, `llc`, `tlb`, `mem`, `timeless_decoding`, etc.) and inline compat helpers for AUX ring `head`/`tail` access.
- Integration role: this is the public contract used by both recorder-side PMU backends and decoder-side session processors.
- Risks/study notes: several structs encode cross-file ownership/lifetime rules informally; the inline head/tail helpers are architecture-sensitive and important for correctness on 32-bit userspace with 64-bit kernels.
