## `sources/bpf-next/tools/perf/arch/x86/tests/insn-x86-dat-src.c`
- Purpose: source-of-truth corpus for the `perf` x86 instruction decoder test. It is not normal runtime logic; it is a large inline-assembly fixture consumed by `gen-insn-x86-dat.awk` / `gen-insn-x86-dat.sh` to generate `insn-x86-dat-32.c` and `insn-x86-dat-64.c`.
- Important structure: `main()` contains two `rdtsc` marker instructions (`Start here` / `Stop here`) that delimit the byte range the awk script extracts. `Expecting: <op> <branch> <rel>` comments annotate selected control-flow instructions for downstream expected Intel PT classification.
- Configuration split: `#ifdef __x86_64__` provides distinct 64-bit and 32-bit corpora, including mode-specific encodings, operand sizes, addressing modes, and newer ISA forms such as AVX-512, AMX, CET, APX, REX2, MPX, Key Locker, PTWRITE, remote atomics, FP16, and FRED.
- Dependencies: tightly coupled to assembler support and to the generator scripts named in the header comment; also coupled to `insn-x86.c`, which includes the generated `.c` data tables.
- Integration role: expands decoder coverage by enumerating many opcode families, prefix interactions, memory forms, masking/broadcast decorators, and branch-classification corner cases. It is effectively ABI/binary-tooling test input for both `insn_decode()` and Intel PT instruction categorization.
- Risks: this file is extremely duplication-heavy and manually curated, so omissions, stale generated outputs, or assembler syntax drift are easy failure modes. The comments explicitly warn that edits require regenerating and committing the derived data files. Some cases are workarounds for toolchain limitations (`.byte` for `jmpabs`), which makes maintenance brittle.
- Study notes: read it as coverage inventory, not algorithmic code. The most meaningful parts are the marker comments, `Expecting:` annotations, and architecture-conditional deltas; the long instruction lists are there to exercise decoder tables and prefix parsing breadth.

## `sources/bpf-next/tools/perf/arch/x86/tests/insn-x86.c`
- Purpose: executes the generated x86 instruction-decoder regression test and verifies both raw decode length and Intel PT instruction classification.
- Important symbols: `struct test_data` defines each case (`data`, expected length/relocation, expected op/branch strings, disassembly text). `test_data_32[]` and `test_data_64[]` include generated fixtures and append a few manual cases (`rdpkru`, `wrpkru`, `erets`, `eretu`).
- Core logic: `get_op()` and `get_branch()` translate textual expectations into Intel PT enum values. `test_data_item()` runs `insn_decode()` and `intel_pt_get_insn()`, then compares length, op, branch, and relative target metadata. `test_data_set()` iterates a whole table.
- Dependencies: `asm/insn.h` for `insn_decode`, Intel PT decoder headers for `intel_pt_get_insn`, and generated include files `insn-x86-dat-32.c` / `insn-x86-dat-64.c`.
- Integration role: bridges the generated assembly corpus into perf’s automated test framework via `test__insn_x86()`. It validates that generic x86 decoding and Intel PT-specific categorization remain aligned.
- Risks: string-to-enum mapping must stay synchronized with Intel PT enum additions; unsupported names return `-1` and will fail tests. Because the main datasets are generated includes, stale generated files can make this test validate the wrong corpus even if this runner is unchanged.
- Study notes: the interesting behavior is in `test_data_item()`: decode once with the generic x86 decoder, then re-interpret with Intel PT metadata rules. The test is intentionally dual-purpose.

## `sources/bpf-next/tools/perf/arch/x86/tests/intel-pt-test.c`
- Purpose: table-driven validation of the Intel PT packet decoder and packet-context transitions, plus a separate hybrid-CPU capability compatibility check.
- Important symbols: the local `struct test_data` captures raw packet bytes, input context, expected `intel_pt_pkt`, expected new context, and whether context must remain unchanged. The large `data[]` array covers many Intel PT packet types and encoding lengths.
- Decoder path: `test_one()` calls `intel_pt_get_packet()`, optionally verifies context stability via `test_ctx_unchanged()`, and compares decoded type/count/payload/context. `dump_packet()`, `decoding_failed()`, and `fail()` provide structured diagnostics.
- Hybrid capability path: `setaffinity()` pins to a CPU, `get_pt_caps()` reads CPUID leaf 20 subleaves, `is_hybrid()` checks CPUID leaf 7 EDX bit 15, and `compare_caps()` enforces that later CPUs do not regress required Intel PT capability bits relative to CPU 0.
- Dependencies: Intel PT packet decoder APIs, perf test infrastructure, x86 `cpuid()` helper, CPU topology helpers (`cpu__max_cpu`, `cpumap`), and scheduler affinity.
- Integration role: this is the low-level correctness harness for binary PT stream parsing, independent of higher-level trace decoding. The hybrid test adds platform-level validation that PT capabilities are compatible across heterogeneous cores.
- Risks: the byte tables are highly specific and easy to break if decoder semantics change; context-sensitive packets can fail subtly. The hybrid test assumes CPU 0 as baseline and masks only selected CPUID bits, so it is deliberately partial rather than exhaustive.
- Study notes: split mental model into two halves: packet decoding coverage (`data[]`) and CPUID capability comparison (`test__intel_pt_hybrid_compat`). The first is protocol parsing; the second is platform consistency.

## `sources/bpf-next/tools/perf/arch/x86/tests/regs_load.S`
- Purpose: assembly helper that snapshots the current register state into a caller-supplied buffer for x86 perf tests.
- Important symbols/configuration: fixed byte offsets (`AX`..`R15`) define the serialized layout. `SYM_FUNC_START(perf_regs_load)` has separate 64-bit and 32-bit implementations under `HAVE_ARCH_X86_64_SUPPORT`.
- Core behavior: stores general-purpose registers, computes a call-adjusted stack pointer (`SP`) by skipping the current return address, stores the saved return address as `IP`, and zero-fills segment/flag slots rather than reading actual CPU state.
- Dependencies: Linux linkage macros from `<linux/linkage.h>` and the consumer’s expected register-buffer layout.
- Integration role: provides a predictable ABI boundary from C tests into raw register capture without depending on compiler register allocation or unwind metadata.
- Risks: the layout is hard-coded and must match the consuming C-side struct exactly. Segment registers and flags are not real values here, only placeholders, so tests must not over-interpret them. The 32-bit version temporarily repurposes stack/register state to recover `%edi`, which is subtle but intentional.
- Study notes: this is a serialization shim, not a full architectural context capture. The `.note.GNU-stack` trailer is important for non-executable stack linkage hygiene.

## `sources/bpf-next/tools/perf/arch/x86/tests/topdown.c`
- Purpose: validates that parsed x86 topdown PMU events are tagged correctly as “slots” or “metrics” by perf’s architecture helpers.
- Important symbols: `event_cb()` parses each PMU event string into an `evlist`, then inspects each `evsel` using `arch_is_topdown_slots()` and `arch_is_topdown_metrics()`. `test__x86_topdown()` scans core PMUs and runs the callback for each event.
- Heuristics: the callback classifies event names by substring checks such as `"slots"`, `"topdown"`, and several known false-positive names (`uops_retired.slots`, `topdown.*_slots`, `slots_p`) that should not be treated as generic topdown slots/metrics.
- Dependencies: topdown utility helpers, PMU/event enumeration (`perf_pmu__for_each_event`, `perf_pmus__scan_core`), event parser, and `evlist`/`evsel` infrastructure.
- Integration role: protects perf’s event naming/metadata logic from regressions where parsed events would be grouped or treated as perf-metrics incorrectly.
- Risks: name-based matching is necessarily brittle; new PMU event names that contain `slots` or `topdown` may need explicit exceptions. The test only runs when `topdown_sys_has_perf_metrics()` reports support.
- Study notes: the file is about semantic labeling, not counter execution. The main value is the negative cases that guard against over-broad substring classification.

## `sources/bpf-next/tools/perf/arch/x86/util/auxtrace.c`
- Purpose: x86-specific AUX trace backend selection for perf recording.
- Important symbols: `auxtrace_record__init_intel()` scans an `evlist` for events using Intel PT or Intel BTS PMU types and selects the corresponding recorder init function. `auxtrace_record__init()` gates this by CPU vendor string.
- Core logic: detects PMU presence via `perf_pmus__find(INTEL_PT_PMU_NAME/INTEL_BTS_PMU_NAME)`, walks the event list, rejects simultaneous PT+BTS use, and dispatches to `intel_pt_recording_init()` or `intel_bts_recording_init()`.
- Dependencies: perf PMU registry, event list iteration, CPUID string helpers from `header.c`, and Intel-specific auxtrace recording modules.
- Integration role: centralizes architecture/vendor-specific auxtrace initialization so generic perf code can ask for an auxtrace recorder without hardcoding Intel selection logic.
- Risks: only `GenuineIntel,` is recognized here; non-Intel x86 vendors return no auxtrace backend. Mixed PT/BTS configurations are rejected early, which is correct but user-visible.
- Study notes: the vendor gate is string-prefix based, using the formatted CPUID buffer from `get_cpuid()`. This file is policy/glue, not decoder logic.

## `sources/bpf-next/tools/perf/arch/x86/util/cpuid.h`
- Purpose: inline CPUID helper that is safe across 32-bit/64-bit and PIC-sensitive builds.
- Important symbols: `cpuid(op, op2, a, b, c, d)` preserves `%ebx/%rbx` before executing the instruction, returning outputs through the provided pointers. `get_cpuid_0()` is declared for the implementation in `header.c`.
- Key implementation detail: on x86-64 it moves `%rbx` to `%rdi`, issues `cpuid`, then swaps back; on 32-bit it `pushl`/`popl`s `%ebx` and routes the `ebx` result via `%edi`. The comment explains why `%ebx/%rbx` must be preserved in PIC and dynamic stack-allocation scenarios.
- Dependencies: inline asm ABI assumptions and the C compiler’s register constraint handling (`"=D"` for the saved/result `b` output).
- Integration role: foundational low-level helper for CPU/vendor/capability discovery throughout the x86 perf code.
- Risks: any constraint or register-preservation mistake here would corrupt callers broadly. The implementation is intentionally architecture-specific and delicate because CPUID clobbers a register the toolchain may rely on.
- Study notes: this file is small but critical. The preservation strategy is the main thing to understand.

## `sources/bpf-next/tools/perf/arch/x86/util/event.c`
- Purpose: x86-64-specific synthesis of extra kernel mmap records for perf event streams.
- Important symbols: `perf_event__synthesize_extra_kmaps_cb()` filters maps using `__map__is_extra_kernel_map()`, builds a synthetic `PERF_RECORD_MMAP`, and emits it through `perf_tool__process_synth_event()`. `perf_event__synthesize_extra_kmaps()` allocates scratch storage and iterates kernel maps.
- Core details: synthesized record size includes aligned filename storage plus `machine->id_hdr_size`. `event->header.misc` distinguishes host vs guest kernel mappings via `machine__is_host()`.
- Dependencies: perf core map/machine/tool/event abstractions, kernel map naming via `kmap->name`, and `zalloc` for event scratch space.
- Integration role: ensures consumers see extra kernel mappings that are not covered by the normal map set, improving symbolization and address-space reconstruction for x86 perf sessions.
- Risks: only built on `__x86_64__`; 32-bit x86 gets no implementation here. The code manually constructs variable-sized mmap records, so sizing/alignment mistakes would corrupt synthetic event streams.
- Study notes: focus on the event-shaping logic and the distinction between “extra kernel maps” and normal kernel maps. This is synthetic metadata emission, not sampling.

## `sources/bpf-next/tools/perf/arch/x86/util/evlist.c`
- Purpose: x86-specific event ordering and automatic event insertion logic, mainly for topdown/perf-metrics handling.
- Important symbols: `arch_evlist__cmp()` customizes event ordering; `arch_evlist__add_required_events()` inserts a slots event when topdown metric events exist without one.
- Ordering policy: topdown slots should sort before metrics, and metrics may be pulled forward unless already grouped with the same leader. There is also a separate rule that `retire_lat` events must not become group leaders, so they sort after non-`retire_lat`.
- Dependencies: architecture helpers from `topdown.h`/`evsel.h`, generic `evlist`/`evsel`, and `topdown_insert_slots_event()`.
- Integration role: supports perf stat regrouping so topdown slots/metrics land in PMU-valid group arrangements even when user event order or grouping is suboptimal.
- Risks: ordering rules are policy-heavy and tied to current topdown constraints, documented with several command-line examples in the comment. Changes in PMU behavior or grouping semantics could make the comparator insufficient or surprising.
- Study notes: the long comment is effectively the design spec. `arch_evlist__cmp()` is not a generic sort; it encodes perf stat regrouping behavior for specific x86 event classes.

## `sources/bpf-next/tools/perf/arch/x86/util/evsel.c`
- Purpose: x86-specific `evsel` helpers for sampling configuration, perf-metrics grouping, PMU naming, AMD IBS warnings, and architecture-tailored open error messages.
- Important symbols: `arch_evsel__set_sample_weight()` forces `WEIGHT_STRUCT`; `evsel__sys_has_perf_metrics()`/`arch_evsel__must_be_in_group()` identify topdown-capable events; `arch_evsel__hw_name()` formats hybrid-aware hardware event names; `arch_evsel__apply_ratio_to_prev()` programs `config2` `acr_mask` linkage between grouped events.
- AMD-specific path: `arch__post_evsel_config()` warns once if IBS fetch/op events enable L3-miss-only filtering, because hardware resets sampling period internally and skews effective periods. `amd_evsel__open_strerror()` explains unsupported privilege filters for IBS.
- Intel-specific path: `intel_evsel__open_strerror()` upgrades `EINVAL` into actionable messages for topdown misuse, հատկապես duplicated perf-metric events in the same group or slots not being group leader.
- Dependencies: PMU lookup/format APIs, topdown helpers, environment CPU-vendor detection (`x86__is_amd_cpu()`), event list formatting, and generic `evsel` iteration.
- Integration role: this is the x86 policy layer that turns raw perf attributes into correct platform-specific behavior and better diagnostics.
- Risks: many behaviors are PMU-format and vendor dependent. `arch_evsel__apply_ratio_to_prev()` assumes a precise group order and mutates the previous event’s `config2`, so misuse or unexpected preexisting `config2` causes unsupported configurations.
- Study notes: the file mixes several concerns, but the main themes are topdown grouping correctness and vendor-specific ergonomics. The `acr_mask` comments are the best guide for understanding grouped ratio behavior.

## `sources/bpf-next/tools/perf/arch/x86/util/evsel.h`
- Purpose: minimal x86-local declaration surface for `evsel__sys_has_perf_metrics()`.
- Important symbols: single prototype, guarded by `_EVSEL_H`.
- Dependencies: relies on the full `struct evsel` definition being visible at include sites through other headers.
- Integration role: exposes the x86 perf-metrics capability check to sibling x86 utility code without pulling in the implementation file.
- Risks: very thin header; any signature drift in `evsel.c` would require manual synchronization.
- Study notes: this header is intentionally narrow and only exists to break include dependencies cleanly.

## `sources/bpf-next/tools/perf/arch/x86/util/header.c`
- Purpose: x86 CPUID string construction and CPUID-pattern matching utilities for perf headers and PMU mapping.
- Important symbols: `get_cpuid_0()` builds the 12-byte vendor string from CPUID leaf 0. `__get_cpuid()` formats `vendor,family,model,step` or `vendor-family-model-step` strings after decoding leaf 1 family/model extensions. `get_cpuid()`, `get_cpuid_str()`, `is_full_cpuid()`, and `strcmp_cpuid_str()` are the public helpers.
- Core details: family/model normalization follows x86 extended family/model rules. `__get_cpuid()` uses a `$` terminator in the format string to detect truncation and returns `ENOBUFS` if the buffer was too small.
- Matching behavior: `strcmp_cpuid_str()` treats `mapcpuid` as a regex, optionally ignores stepping when the mapping string is not in full `vendor-family-model-stepping` form, and requires full IDs when the map string is full.
- Dependencies: `cpuid.h` low-level helper, libc regex APIs, and perf logging.
- Integration role: feeds vendor gating (`auxtrace.c`), PMU/platform matching, and user-visible CPUID identification strings.
- Risks: regex-based matching is flexible but easy to misuse with invalid expressions. The truncation sentinel approach is simple but unusual; callers must respect the return code.
- Study notes: the distinction between “full CPUID” and prefix-style matching matters. This file is about platform identity formatting and matching, not feature-bit decoding.
