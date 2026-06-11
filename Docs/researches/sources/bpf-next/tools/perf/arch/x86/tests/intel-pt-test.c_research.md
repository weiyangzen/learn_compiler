# Research: sources/bpf-next/tools/perf/arch/x86/tests/intel-pt-test.c

Source group: `group-004438-debde4d4535b`
Grouped report: `Docs/researches/groups/group-004438-debde4d4535b_research.md`

## `sources/bpf-next/tools/perf/arch/x86/tests/intel-pt-test.c`
- Purpose: table-driven validation of the Intel PT packet decoder and packet-context transitions, plus a separate hybrid-CPU capability compatibility check.
- Important symbols: the local `struct test_data` captures raw packet bytes, input context, expected `intel_pt_pkt`, expected new context, and whether context must remain unchanged. The large `data[]` array covers many Intel PT packet types and encoding lengths.
- Decoder path: `test_one()` calls `intel_pt_get_packet()`, optionally verifies context stability via `test_ctx_unchanged()`, and compares decoded type/count/payload/context. `dump_packet()`, `decoding_failed()`, and `fail()` provide structured diagnostics.
- Hybrid capability path: `setaffinity()` pins to a CPU, `get_pt_caps()` reads CPUID leaf 20 subleaves, `is_hybrid()` checks CPUID leaf 7 EDX bit 15, and `compare_caps()` enforces that later CPUs do not regress required Intel PT capability bits relative to CPU 0.
- Dependencies: Intel PT packet decoder APIs, perf test infrastructure, x86 `cpuid()` helper, CPU topology helpers (`cpu__max_cpu`, `cpumap`), and scheduler affinity.
- Integration role: this is the low-level correctness harness for binary PT stream parsing, independent of higher-level trace decoding. The hybrid test adds platform-level validation that PT capabilities are compatible across heterogeneous cores.
- Risks: the byte tables are highly specific and easy to break if decoder semantics change; context-sensitive packets can fail subtly. The hybrid test assumes CPU 0 as baseline and masks only selected CPUID bits, so it is deliberately partial rather than exhaustive.
- Study notes: split mental model into two halves: packet decoding coverage (`data[]`) and CPUID capability comparison (`test__intel_pt_hybrid_compat`). The first is protocol parsing; the second is platform consistency.
