## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/trace.c`
Purpose: mmap-backed append-only trace buffer plus human-readable dump helpers for EBB/PMU tests. Key symbols: `trace_buffer_allocate()`, internal `trace_alloc*()`, `trace_log_{reg,counter,string,indent,outdent}()`, `trace_buffer_print()`, and `trace_decode_reg()` for SPR name mapping; depends on [trace.h](sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/trace.h) and libc `mmap/printf`. Integration role: lightweight diagnostics when PMU/EBB tests need structured event traces. Risks/study notes: `struct trace_entry.length` is only `u8`, so long payloads can truncate metadata; `trace_check_bounds()` rejects allocations ending exactly at buffer end; code relies on GNU `void *` arithmetic.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/ebb/trace.h`
Purpose: ABI for the tiny tracing facility used by EBB tests. Important symbols/config: trace type IDs, packed-ish `struct trace_entry { u8 type; u8 length; u8 data[]; }`, `struct trace_buffer`, and public logging/printing APIs; depends on `utils.h` for `u8/u64/bool`. Integration role: shared contract between tracing producers and printers. Risks/study notes: payload length is hard-limited to 255 bytes, and the in-memory layout is part of the printer/allocator contract.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event.c`
Purpose: small userspace wrapper around `perf_event_open` and common perf event lifecycle/reporting. Key symbols: `perf_event_open()`, `event_init*()`, `event_open*()`, `event_{enable,disable,reset,read,report}()`; important config is `read_format = PERF_FORMAT_TOTAL_TIME_ENABLED | PERF_FORMAT_TOTAL_TIME_RUNNING`, and sampling init sets `sample_period=1000`, `sample_type=PERF_SAMPLE_REGS_INTR`, `disabled=1`. Integration role: common backend for most PMU selftests. Risks/study notes: callers must fill extra sampling fields like `sample_regs_intr` themselves; `event_read()` assumes kernel read layout exactly matches `event.result`; error handling is simple and does not preserve detailed errno context beyond `perror`.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event.h`
Purpose: shared event wrapper definition used across PMU tests. Important symbols/config: `struct event` embeds `struct perf_event_attr`, logical name, fd, fixed read-result tuple, and optional mmap sample buffer; declares all lifecycle helpers from `event.c`. Integration role: central test abstraction over raw perf fds. Risks/study notes: the comment explicitly ties `result` layout to `read_format`, so changing one without the other breaks reads.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/Makefile`
Purpose: build manifest for PMU event-code validation binaries. Important config: `TEST_GEN_PROGS` enumerates constraint/validity tests, includes `../../../lib.mk` and `../../flags.mk`, forces `CFLAGS += -m64`, and links each test against shared harness/helpers (`harness.c`, `utils.c`, `event.c`, `lib.c`, `sampling_tests/misc.c`). Integration role: groups event-code tests around a shared helper stack. Risks/study notes: every binary depends on common PMU helpers, so helper ABI changes fan out broadly.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/blacklisted_events_test.c`
Purpose: verifies Power9 DD2.1/DD2.2 blacklisted raw events are rejected by `perf_event_open`. Important symbols/config: blacklist arrays `blacklist_events_dd21/dd22`, `check_for_power9_version()`, `PVR_POWER9_CUMULUS`, and loops over `event_init()+event_open()`. Dependencies: `event.h`, `sampling_tests/misc.h`, and platform/PVR macros from shared helpers. Integration role: regression coverage for model-specific PMU driver deny-lists. Risks/study notes: logic depends on global `pvr` set by `platform_check_for_tests()` and uses non-obvious `pvr_min` gating, so ordering matters.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/event_alternatives_tests_p10.c`
Purpose: checks POWER10/11 PMU event-alternative scheduling in grouped events. Important symbols/config: raw event constants `EventCode_1..4`, leader events `0x0001e` and `0x00002`, and grouped opens via `event_open_with_group()`. Integration role: validates that PMU driver remaps alternative encodings onto different PMCs so otherwise conflicting groups can schedule. Risks/study notes: comments mention alternative encodings as the expected kernel behavior; failures likely indicate scheduler/PMU table regressions, not test logic.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/event_alternatives_tests_p9.c`
Purpose: POWER9 variant of alternative-event scheduling validation. Important symbols/config: tests leaders `PM_RUN_CYC_ALT`, `PM_INST_DISP`, `PM_BR_2PATH`, `PM_LD_MISS_L1`, `PM_RUN_INST_CMPL_ALT` against sibling raw codes that would otherwise conflict on the same PMC. Integration role: exercises driver alternative tables one case at a time. Risks/study notes: tightly coupled to exact alternative mappings documented in comments; if mappings change intentionally, test expectations must be updated.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/generic_events_valid_test.c`
Purpose: validates which `PERF_TYPE_HARDWARE` generic events are accepted on POWER9 vs POWER10/11. Important symbols/config: repeated `event_init_opts(..., PERF_TYPE_HARDWARE, ...)` opens for each generic counter kind; skips generic-compat PMU. Integration role: checks platform PMU driver’s generic-event map, not raw-event encoding. Risks/study notes: the file inconsistently uses `mfspr(SPRN_PVR)` directly for POWER10/11 checks but `PVR_VER()` elsewhere, which is worth reviewing because other tests consistently compare version fields.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_cache_test.c`
Purpose: verifies group scheduling rejects mismatched L1 cache-select qualifier bits. Important symbols/config: `EventCode_1..3`, leader/sibling grouped opens, and comment mapping to MMCR1 cache select bits. Integration role: covers kernel constraint logic across grouped raw events. Risks/study notes: the test assumes raw event encodings faithfully isolate cache-select differences; failures can stem from driver decode or scheduler constraint code.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_l2l3_sel_test.c`
Purpose: checks ISA v3.1-only group constraint on `l2l3_sel` MMCR0 field. Important symbols/config: `have_hwcap2(PPC_FEATURE2_ARCH_3_1)` gate, leader `0x010000046080`, and pass/fail siblings that differ only in L2/L3 selector bits. Integration role: POWER10+/ISA 3.1 coverage for newer event-code fields. Risks/study notes: hard-gated to v3.1, so generic-compat or older hardware skips all coverage.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_mmcra_sample_test.c`
Purpose: ensures grouped events with different MMCRA sampling bits cannot co-schedule. Important symbols/config: `EventCode_1..3` encode load-only/store-only sampling variants; leader plus sibling tests use `event_open_with_group()`. Integration role: regression guard for sampling-field compatibility in PMU scheduling. Risks/study notes: no extra platform gating beyond shared PMU support, so it assumes the field interpretation is stable across supported chips.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_pmc56_test.c`
Purpose: validates PMC5/PMC6 raw-event restrictions, especially that PMC5/6 events cannot carry unrelated qualifier bits. Important symbols/config: direct opens of invalid encodings like `0x2500fa`, `0x2600f4`, `0x501e0`, `0x35340500fa`. Integration role: covers kernel-side validation of special-purpose counters 5/6. Risks/study notes: this is rejection-only coverage; it does not prove the valid base cases work.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_pmc_count_test.c`
Purpose: confirms a group cannot exceed the number of programmable PMCs 1-4. Important symbols/config: `events[5]` with one leader and four siblings, expecting the fourth sibling open to fail. Integration role: basic PMU scheduler capacity check. Risks/study notes: only siblings 1-3 are explicitly closed; leader/failed final sibling are left to process teardown.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_radix_scope_qual_test.c`
Purpose: tests ISA v3.1 group constraint on `radix_scope_qual` event bits. Important symbols/config: `EventCode_1/2`, explicit ISA 3.1 gate, and a mismatched sibling `0x200fc` expected to fail. Integration role: covers a field that is reserved on older PMUs and meaningful on newer ones. Risks/study notes: comments have minor typos, but behavior intent is clear: one-bit compatibility across the whole group.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_repeat_test.c`
Purpose: verifies two grouped events cannot request the same PMC. Important symbols/config: `EventCode1` and `EventCode2`, leader on PMC2, same-code sibling expected fail, different-PMC sibling expected pass. Integration role: simple sanity check for duplicate-counter allocation rejection. Risks/study notes: relies on encoded PMC placement being stable in the driver’s event decoder.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_thresh_cmp_test.c`
Purpose: validates grouped threshold-compare compatibility, with POWER10+ using `attr.config1` and POWER9 encoding threshold in raw config. Important symbols/config: `p9_*` and `p10_*` event codes, `leader.attr.config1 = 1000/2000`, and `have_hwcap2(PPC_FEATURE2_ARCH_3_1)` split. Integration role: bridges raw-event and auxiliary-config threshold programming across PMU generations. Risks/study notes: especially useful because `config1` is easy to mishandle in drivers; this file explicitly checks that path.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_thresh_ctl_test.c`
Purpose: checks grouped events must agree on MMCRA threshold start/stop control bits. Important symbols/config: `EventCode_1..3` and grouped pass/fail expectations based on `thresh_ctl`. Integration role: constraint validation for another MMCRA-derived scheduling dimension. Risks/study notes: comments say “MMCR0: 48-55” while discussing MMCRA threshold control, so the code is more authoritative than the prose.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_thresh_sel_test.c`
Purpose: tests grouped-event compatibility for threshold-selection bits. Important symbols/config: `EventCode_1..3`, leader/sibling open pattern, and comment mapping to MMCRA threshold select. Integration role: complements `thresh_ctl` and `thresh_cmp` coverage. Risks/study notes: like adjacent tests, it assumes raw encodings isolate the target field cleanly.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_constraint_unit_test.c`
Purpose: validates the POWER9-era rule that unit values 6-9 require one group member on PMC4. Important symbols/config: `EventCode_1` (PMC2), `EventCode_2` (PMC4), `EventCode_3` (unit/L2 miss sibling), and skip on ISA 3.1. Integration role: tests non-trivial cross-event unit/PMC scheduling rules. Risks/study notes: it groups a sibling with `events[0].fd` even though `events[0]` is expected to fail opening, so the “group” case can degenerate into a non-group open.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/group_pmc56_exclude_constraints_test.c`
Purpose: checks PMC5/PMC6 are excluded from normal group constraint bit matching. Important symbols/config: group of `0x500fa`, `0x600f4`, and `0x22C040`; leader plus grouped siblings are all expected to open. Integration role: covers the special-case scheduler path for PMC5/6. Risks/study notes: comments imply this is about constraint exclusion, so a failure could mean either special counters are being treated too strictly or group semantics regressed.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/hw_cache_event_type_test.c`
Purpose: validates `PERF_TYPE_HW_CACHE` event triplets accepted/rejected by the Power PMU driver. Important symbols/config: four encoded cache triplets, one valid L1D read miss and three invalid cases (zero entry, `-1` entry, invalid result selector). Integration role: exercises the kernel’s hw-cache translation table rather than raw POWER event tables. Risks/study notes: skip on generic-compat PMU reflects that the mapping is platform-driver specific.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/invalid_event_code_test.c`
Purpose: checks reserved raw-event bits are rejected on POWER9 but accepted on ISA 3.1 when those bits became meaningful. Important symbols/config: `EventCode_1` (MMCR3 bits), `EventCode_2` (radix scope qual), ISA split via `have_hwcap2(PPC_FEATURE2_ARCH_3_1)`. Integration role: regression coverage for generation-specific event decode rules. Risks/study notes: `EventCode_3` is defined but unused in the visible file.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/reserved_bits_mmcra_sample_elig_mode_test.c`
Purpose: verifies reserved MMCRA random-sampling mode values are rejected. Important symbols/config: explicit raw encodings for reserved SM values plus generation-specific reserved value `0x10` (POWER10/11) or `0xC` (POWER9). Integration role: targeted validation of PMU sampling-mode input sanitization. Risks/study notes: uses repeated one-off opens rather than a table, so adding/removing reserved values requires manual edits.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/event_code_tests/reserved_bits_mmcra_thresh_ctl_test.c`
Purpose: checks reserved MMCRA threshold start/stop patterns (`0b11110000/0b00001111`) are rejected. Important symbols/config: two raw encodings `0xf0340401e0` and `0x0f340401e0`. Integration role: narrow validation of reserved threshold-control encodings. Risks/study notes: compact and clear, but only covers two explicit reserved patterns.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/l3_bank_test.c`
Purpose: regression test for L3 bank handling, referencing a historical fix. Important symbols/config: allocates a sparse-touch buffer, opens raw event `0x84918F`, performs cache-touch workload, then requires non-zero `running/enabled` counts. Integration role: older functional PMU test outside the event-code/sampling families. Risks/study notes: it proves the event ran, not a precise count; commit reference in comment is valuable historical context.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/lib.c`
Purpose: common process-sync/platform helpers for PMU selftests. Key symbols: pipe-based `sync_with_child()/wait_for_parent()/notify_parent*()`, child lifecycle helpers `wait_for_child()/kill_child_and_wait()/eat_cpu()`, `/proc/self/maps` parser, and `require_paranoia_below()`. Integration role: shared scaffolding for forked workloads and environment detection. Risks/study notes: `eat_cpu()` is declared to return `pid_t` but semantically returns the test function’s status code, which is API-confusing; `parse_proc_maps()` is best-effort and only records executable libc/vdso mappings.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/lib.h`
Purpose: public declarations for PMU helper routines and simple shared types. Important symbols/config: `union pipe`, process-sync APIs, `struct addr_range`, globals `libc` and `vdso`, and `parse_proc_maps()`. Integration role: lets tests share the helpers in `lib.c` without pulling in implementation details. Risks/study notes: `eat_cpu()`’s declared return type reinforces the semantic mismatch visible in `lib.c`.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/loop.S`
Purpose: synthetic PowerPC instruction loops used to trigger PMU overflows with predictable instruction mixes. Important symbols/config: `thirty_two_instruction_loop` (tight 32-ish instruction loop) and `thirty_two_instruction_loop_with_ll_sc` (includes `ldarx/stdcx.` retry path). Integration role: reusable low-level workloads for sampling tests that need stable PMU state. Risks/study notes: exact instruction-count assumptions matter to tests; the LL/SC loop includes retry behavior, so contention could perturb counts.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/per_event_excludes.c`
Purpose: verifies per-event exclude flags can coexist inside a perf group and still run simultaneously. Important symbols/config: four hardware instruction events with different `exclude_{user,kernel,hv}` combinations, enabled via `prctl(PR_TASK_PERF_EVENTS_ENABLE)`, then read and compared. Integration role: tests a PMU feature that allows heterogeneous privilege filters within one group. Risks/study notes: the workload is just a big empty loop, so counts are not exact, but enabled/running equality and subset ordering are the real assertions.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/Makefile`
Purpose: build manifest for PMU sampling/MMCR validation tests. Important config: `TEST_GEN_PROGS` lists MMCR/MMCRA/BHRB/extended-reg binaries, includes shared lib/flags makefiles, forces `-m64`, and links against `event.c`, `lib.c`, `misc.c`, `loop.S`, and `branch_loops.S`. Integration role: centralizes the sampling-test suite and its common low-level dependencies. Risks/study notes: many tests depend on assembly helpers and shared decode logic in `misc.*`, so breakage there is cross-cutting.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/bhrb_filter_map_test.c`
Purpose: validates which `branch_sample_type` filters the Power BHRB implementation accepts on POWER9 vs POWER10/11. Important symbols/config: `bhrb_filter_map_valid_common`, `bhrb_filter_map_valid_p10`, `PERF_SAMPLE_BRANCH_*` bit loops, and a branch-stack sampling event based on raw `0x1001e`. Integration role: exercises perf’s branch-stack filter validation path. Risks/study notes: it intentionally tests both single valid filters and an invalid combination of two valid filters.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/bhrb_no_crash_wo_pmu_test.c`
Purpose: ensures enabling branch-stack sampling does not crash even on generic-compat/no-PMU environments. Important symbols/config: uses a software perf event with `PERF_SAMPLE_BRANCH_STACK`; return code is intentionally ignored. Integration role: crash-regression coverage for unsupported environments rather than functional PMU validation. Risks/study notes: because success/failure of `event_open()` is ignored, the only assertion is “no kernel/userspace crash”.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/check_extended_reg_test.c`
Purpose: checks whether the platform accepts extended interrupt-register masks for sampling. Important symbols/config: `platform_extended_mask = perf_get_platform_reg_mask()` and `check_extended_regs_support()`, gated to ISA 3.0+ and non-generic-compat PMU. Integration role: capability probe turned into a selftest. Risks/study notes: meaningful mostly as a driver/kernel capability check; actual register decoding is delegated to `misc.c`.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/intr_regs_no_crash_wo_pmu_test.c`
Purpose: makes sure `PERF_SAMPLE_REGS_INTR` does not crash in unsupported environments. Important symbols/config: software event, `sample_period=1000`, `sample_type=PERF_SAMPLE_REGS_INTR`, ignored `event_open()` status. Integration role: safety regression test mirroring the BHRB no-crash case. Risks/study notes: no functional assertions beyond stability.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/misc.c`
Purpose: shared PMU sampling support: platform detection, raw-event field decode metadata, mmap sample-ring readers, interrupt-register extraction, threshold encoding, and generic-compat detection. Important symbols/config: global `pvr`, `platform_extended_mask`, `init_ev_encodes()`, `perf_get_platform_reg_mask()`, `check_pvr_for_sampling_tests()`, `event_sample_buf_mmap()`, `__event_read_samples()`, `get_intr_regs()`, `get_reg_value()`, `get_thresh_cmp_val()`, and `check_for_generic_compat_pmu()`. Integration role: core helper layer for nearly every sampling/MMCR test. Risks/study notes: `__event_read_samples()` uses `sizeof(header)` instead of `sizeof(*header)` but on 64-bit Power that happens to match the header size; `get_reg_value()` can shift by `register_bit_position - 1`, which is unsafe for low-numbered regs; successful `check_extended_regs_support()` leaks the opened perf fd.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/misc.h`
Purpose: shared constants, globals, field-extraction macro, helper declarations, and register-field accessors for MMCR/MMCRA decoding. Important symbols/config: `POWER9/10/11`, `PERF_POWER{9,10,11}_MASK`, `EV_CODE_EXTRACT(x, y)`, declarations from `misc.c`, and many inline `get_mmcr*/get_mmcra_*` helpers. Integration role: the “decode vocabulary” used by sampling tests to compare sampled SPR values with event encodings. Risks/study notes: correctness depends on `misc.c` having initialized the global masks/shifts first.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr0_cc56run_test.c`
Purpose: samples an overflowing PMC5 event and checks MMCR0 `cc56run` was set. Important symbols/config: raw sampling event `0x500fa`, `sample_regs_intr = platform_extended_mask`, `event_sample_buf_mmap()`, `collect_samples()`, and `get_mmcr0_cc56run()`. Integration role: one of several field-specific MMCR0 verification tests. Risks/study notes: assumes at least one sample fits in a 1-page ring and never `munmap()`s the sample buffer.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr0_exceptionbits_test.c`
Purpose: validates sampled MMCR0 state for exception-related bits `pmae` and `pmao`. Important symbols/config: PMC5 event `0x500fa`, interrupt-register capture, and assertions that `pmae` is clear while `pmao` is set. Integration role: verifies overflow-side MMCR0 state, not just event acceptance. Risks/study notes: same buffer-handling pattern and assumptions as neighboring sampling tests.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr0_fc56_pmc1ce_test.c`
Purpose: checks MMCR0 `fc56` and `pmc1ce` when sampling a PMC1 event. Important symbols/config: event `0x1001e`, sampled interrupt regs, and `get_mmcr0_fc56()/get_mmcr0_pmc1ce()`. Integration role: field-specific validation of how the kernel programmed MMCR0 for a PMC1 sampling event. Risks/study notes: the test validates only sampled state after overflow, so a no-sample failure can hide programming bugs.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr0_fc56_pmc56_test.c`
Purpose: verifies MMCR0 `fc56` stays clear when using PMC5. Important symbols/config: PMC5 event `0x500fa`, sampled MMCR0, negative assertion via `get_mmcr0_fc56()`. Integration role: complements the PMC1 `fc56` coverage. Risks/study notes: good example of verifying absence of a bit, not just presence.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr0_pmccext_test.c`
Purpose: checks MMCR0 `pmccext` on ISA 3.1 systems for a PMC4 sampling event. Important symbols/config: ISA 3.1 gate, event `0x4001e`, and `get_mmcr0_pmccext()`. Integration role: POWER10+ MMCR0 extension-bit coverage. Risks/study notes: platform-gated, so older systems get no coverage here.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr0_pmcjce_test.c`
Purpose: validates MMCR0 `pmcjce` is set for a PMC5 sampling event. Important symbols/config: event `0x500fa`, sampled `MMCR0`, and `get_mmcr0_pmcjce()`. Integration role: another single-bit MMCR0 regression test. Risks/study notes: structurally identical to nearby tests, so common-helper regressions can break many files at once.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr1_comb_test.c`
Purpose: verifies sampled MMCR1 `comb` field matches the raw event encoding. Important symbols/config: event `0x46880`, LL/SC workload `thirty_two_instruction_loop_with_ll_sc()`, and `EV_CODE_EXTRACT(..., comb)` vs `get_mmcr1_comb()`. Integration role: checks event-decoder to MMCR1 programming fidelity. Risks/study notes: LL/SC-heavy workload is deliberate because combine semantics matter for that event.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr1_sel_unit_cache_test.c`
Purpose: validates MMCR1 `pmcxsel`, `unit`, and `cache` fields against a cache-miss event encoding. Important symbols/config: event `0x21c040`, sparse memory-touch workload, and three field comparisons against sampled `MMCR1`. Integration role: high-value end-to-end check of PMU programming for a realistic cache event. Risks/study notes: unlike most neighbors, it sets `sample_period = 1` to force quick overflow.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr2_fcs_fch_test.c`
Purpose: checks sampled MMCR2 freeze-control bits (`fcs` or `fch`) match privilege exclusion mode. Important symbols/config: SIGUSR2 handler inspects `MSR_HV`, event `0x1001e` with `exclude_kernel = 1`, and comparison against `get_mmcr2_fcs()/get_mmcr2_fch()`. Integration role: links userspace event modifiers to sampled MMCR2 state. Risks/study notes: outcome depends on whether the test is running in HV mode, which the signal handler infers dynamically.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr2_l2l3_test.c`
Purpose: checks MMCR2 `l2l3` field for an ISA 3.1 event encoding. Important symbols/config: ISA 3.1 gate, event `0x010000046080`, sparse memory workload, and `EV_CODE_EXTRACT(..., l2l3)` vs `get_mmcr2_l2l3()`. Integration role: validates newer L2/L3 selector programming via sampled SPR state. Risks/study notes: only meaningful on newer hardware where `get_mmcr2_l2l3()` is implemented.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcr3_src_test.c`
Purpose: validates MMCR3 source-field programming on ISA 3.1. Important symbols/config: event `0x1340000001c040`, LL/SC workload, sampled `MMCR3`, and `EV_CODE_EXTRACT(..., mmcr3_src)` vs `get_mmcr3_src()`. Integration role: end-to-end coverage for a field that is reserved on older hardware. Risks/study notes: very dependent on `init_ev_encodes()` setting the right field masks for POWER10/11.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcra_bhrb_any_test.c`
Purpose: checks MMCRA `ifm` encoding for BHRB “any branch” sampling. Important symbols/config: instruction event `0x500fa`, `PERF_SAMPLE_BRANCH_STACK`, `branch_sample_type = PERF_SAMPLE_BRANCH_ANY`, and expected `IFM_ANY_BRANCH = 0x0`. Integration role: verifies branch-stack request bits become the expected MMCRA filter mode. Risks/study notes: depends on successful branch-stack support and sampled interrupt-reg availability.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcra_bhrb_cond_test.c`
Purpose: ISA 3.1-only validation of MMCRA `ifm` for conditional-branch BHRB sampling. Important symbols/config: `PERF_SAMPLE_BRANCH_COND` and expected `IFM_COND_BRANCH = 0x3`. Integration role: newer-platform branch-filter programming check. Risks/study notes: power9 intentionally lacks this mode, so the ISA gate is essential.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcra_bhrb_disable_no_branch_test.c`
Purpose: verifies MMCRA `bhrb_disable` is set for non-branch samples on ISA 3.1. Important symbols/config: instruction sampling without `PERF_SAMPLE_BRANCH_STACK`, expected positive `get_mmcra_bhrb_disable()`. Integration role: tests that the kernel actively disables BHRB when not requested. Risks/study notes: complements the branch-enabled variant rather than duplicating it.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcra_bhrb_disable_test.c`
Purpose: verifies MMCRA `bhrb_disable` is clear when branch-stack sampling is requested. Important symbols/config: `PERF_SAMPLE_BRANCH_STACK` plus `PERF_SAMPLE_BRANCH_ANY`, negative assertion on `get_mmcra_bhrb_disable()`. Integration role: pairwise check with the no-branch test. Risks/study notes: useful for catching inverted bit handling.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcra_bhrb_ind_call_test.c`
Purpose: ISA 3.1-only validation of MMCRA `ifm` for indirect-call branch sampling. Important symbols/config: workload `indirect_branch_loop()`, `PERF_SAMPLE_BRANCH_IND_CALL`, expected `IFM_IND_BRANCH = 0x2`. Integration role: checks BHRB programming for a mode unavailable on POWER9. Risks/study notes: relies on `branch_loops.S` behavior, which is not visible in this subset.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcra_thresh_cmp_test.c`
Purpose: end-to-end verification of sampled MMCRA threshold compare value, including POWER10+ `config1` encoding rules. Important symbols/config: `p9_EventCode`, `p10_EventCode`, `event.attr.config1 = 1000`, `get_thresh_cmp_val()`, and `get_mmcra_thd_cmp()`. Integration role: high-value bridge between raw-event/config1 inputs and sampled MMCRA state. Risks/study notes: explicitly skips compat mode because auxv/platform mismatches would make interpretation unreliable.

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/mmcra_thresh_marked_sample_test.c`
Purpose: broad MMCRA validation for threshold select/start/stop, marked bit, random-sample eligibility, sample mode, and SDAR mode. Important symbols/config: event `0x35340401e0` and multiple `EV_CODE_EXTRACT()` vs `get_mmcra_*()` comparisons from sampled `MMCRA`. Integration role: most comprehensive single-file MMCRA programming check in this subset. Risks/study notes: because it validates many fields at once, a failure needs follow-up to isolate decode vs sampling-path issues.

## `sources/bpf-next/tools/testing/selftests/powerpc/primitives/Makefile`
Purpose: build manifest for the `load_unaligned_zeropad` primitive selftest. Important config: single `TEST_GEN_PROGS`, include path `-I$(CURDIR)`, and dependency on shared `harness.c`. Integration role: packages a userspace build of copied kernel asm/bit-manipulation headers plus the test harness. Risks/study notes: this subtree intentionally vendors trimmed kernel headers, so local include ordering matters.

## `sources/bpf-next/tools/testing/selftests/powerpc/primitives/asm/asm-compat.h`
Purpose: compatibility macros mapping long/pointer-sized PowerPC instructions for 32-bit vs 64-bit and endian variants. Important symbols/config: `PPC_LL`, `PPC_STL`, `PPC_LCMPI`, `PPC_LONG`, `LWZX_BE/LDX_BE/STWX_BE/STDX_BE`, stack constants, and compiler-specific `DS_FORM_CONSTRAINT`. Integration role: foundational include for the userspace primitive test’s inline asm. Risks/study notes: behavior is heavily preprocessor-driven; wrong arch/compiler defines change emitted instructions.

## `sources/bpf-next/tools/testing/selftests/powerpc/primitives/asm/asm-const.h`
Purpose: small stringify/constant helper header usable from both C and assembler. Important symbols/config: `stringify_in_c(...)` and `ASM_CONST(x)` with assembler vs C branches. Integration role: lets other imported asm headers emit section directives from inline asm safely. Risks/study notes: tiny but central; many macros in sibling headers depend on its exact stringification behavior.

## `sources/bpf-next/tools/testing/selftests/powerpc/primitives/asm/extable.h`
Purpose: local exception-table format and helper macros used by the unaligned-load selftest. Important symbols/config: `struct exception_table_entry`, `extable_fixup()`, `ARCH_HAS_RELATIVE_EXTABLE`, and `EX_TABLE(_fault, _target)` that emits relative fixup pairs. Integration role: critical bridge between faulting inline asm and the SIGSEGV handler in the test binary. Risks/study notes: relative offsets and section names must match the handler’s expectations exactly.

## `sources/bpf-next/tools/testing/selftests/powerpc/primitives/asm/feature-fixups.h`
Purpose: imported kernel macro set for feature-dependent alternate instruction sections and fixup tables. Important symbols/config: `BEGIN/END_*_FTR_SECTION*`, `ALT_*`, `CHECK_ALT_SIZE`, `ASM_FTR_IF*`, plus special fixup sections for STF/flush/nospec/BTB. Integration role: mostly infrastructure for the local `ppc_asm.h`; only a subset is likely exercised by this selftest. Risks/study notes: very config-heavy and assumes kernel-style feature symbols exist; easy to break if pared down too aggressively.

## `sources/bpf-next/tools/testing/selftests/powerpc/primitives/asm/firmware.h`
Purpose: empty placeholder header to satisfy include paths from imported PowerPC asm headers. Integration role: prevents build failures without importing full kernel firmware definitions. Risks/study notes: intentionally no content; any future macro use from this header would fail silently until added.

## `sources/bpf-next/tools/testing/selftests/powerpc/primitives/asm/ppc-opcode.h`
Purpose: empty placeholder for PowerPC opcode definitions. Integration role: included transitively by asm compatibility headers, but unused by the visible selftest code. Risks/study notes: like `firmware.h`, it only works because this subset does not reference missing opcode macros.

## `sources/bpf-next/tools/testing/selftests/powerpc/primitives/asm/ppc_asm.h`
Purpose: large imported PowerPC asm convenience header covering register save/restore macros, stack-frame helpers, feature-fixup glue, address-load helpers, endianness trampolines, and function entry macros. Important symbols/config: `FUNC_START`, `OP_REGS`, `SAVE_GPRS/REST_GPRS`, `LOAD_REG_IMMEDIATE`, `LOAD_REG_ADDR`, `PPC_CREATE_STACK_FRAME`, and many architecture/config branches. Integration role: general-purpose asm toolkit backing the primitive test and sibling asm snippets. Risks/study notes: only a small subset is likely needed here, but the header drags in many config assumptions and empty placeholder headers.

## `sources/bpf-next/tools/testing/selftests/powerpc/primitives/asm/processor.h`
Purpose: empty placeholder for processor-related asm definitions. Integration role: satisfies transitive includes from `ppc_asm.h`. Risks/study notes: harmless only because no visible code needs anything from it.

## `sources/bpf-next/tools/testing/selftests/powerpc/primitives/linux/bitops.h`
Purpose: empty placeholder for Linux bitops helpers. Integration role: included by `word-at-a-time.h` but not used in visible code paths here. Risks/study notes: would need real content if more of the kernel header were exercised.

## `sources/bpf-next/tools/testing/selftests/powerpc/primitives/linux/stringify.h`
Purpose: empty placeholder for Linux stringify helpers. Integration role: satisfies `ppc_asm.h` include structure. Risks/study notes: safe only because stringification comes from other local headers in this subset.

## `sources/bpf-next/tools/testing/selftests/powerpc/primitives/linux/wordpart.h`
Purpose: imported low-level word/bit slicing helpers used by word-at-a-time logic. Important symbols/config: `upper_32_bits`, `lower_32_bits`, `upper_16_bits`, `lower_16_bits`, `REPEAT_BYTE*`, and `aligned_byte_mask(n)`. Integration role: supports portable byte-mask math in [word-at-a-time.h](sources/bpf-next/tools/testing/selftests/powerpc/primitives/word-at-a-time.h). Risks/study notes: endian-sensitive macro behavior matters for zero-byte detection correctness.

## `sources/bpf-next/tools/testing/selftests/powerpc/primitives/load_unaligned_zeropad.c`
Purpose: userspace harness that validates `load_unaligned_zeropad()` by faulting over a protected page and emulating kernel exception-table fixup behavior in a SIGSEGV handler. Important symbols/config: `segv_handler()`, `setup_segv_handler()`, `do_one_test()`, two-page `mmap`, `mprotect`, and `__start___ex_table/__stop___ex_table`. Integration role: functional verification of the imported asm primitive and exception-table metadata. Risks/study notes: test correctness depends on section layout and on `UCONTEXT_NIA()`/`utils.h` abstractions not shown here.

## `sources/bpf-next/tools/testing/selftests/powerpc/primitives/word-at-a-time.h`
Purpose: imported PowerPC word-at-a-time/string-scan helpers plus the inline-asm implementation of `load_unaligned_zeropad()`. Important symbols/config: endian/word-size-specific `has_zero()/prep_zero_mask()/create_zero_mask()/find_zero()/zero_bytemask()`, `FIXUP_SECTION`, and `load_unaligned_zeropad()` using `PPC_LL` plus `EX_TABLE(1b, 3b)`. Integration role: actual primitive under test in this subtree. Risks/study notes: the inline asm depends on local exception-table support and on careful alignment/endian handling; subtle ABI or assembler differences would be hard to debug.

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/Makefile`
Purpose: build manifest for PowerPC ptrace selftests, including TM-only 64-bit binaries. Important config: splits `TM_TESTS`, `TESTS_64`, and generic `TESTS`, adds `-m64` or `-mhtm`, `-fno-pie`, optional `-pthread`, and links shared `harness.c`, `utils.c`, and `lib/reg.S`. Integration role: organizes a broad ptrace regression suite with architecture- and feature-specific flags. Risks/study notes: TM binaries require HTM-capable toolchain/CPU support and a 64-bit build environment.

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/child.h`
Purpose: shared parent/child synchronization helpers built on process-shared semaphores. Important symbols/config: `struct child_sync`, failure macros `CHILD_FAIL_IF`, `PARENT_FAIL_IF`, `PARENT_SKIP_IF_UNSUPPORTED`, and functions `init_child_sync()/wait_*()/prod_*()`. Integration role: common coordination layer for pkey/core-pkey ptrace tests. Risks/study notes: functions are defined directly in the header and are not `static`, so they are safe only because each test is built as a separate binary.

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/core-pkey.c`
Purpose: verifies AMR/IAMR/UAMOR pkey register state is written into core dumps via the `NT_PPC_PKEY` note. Important symbols/config: shared-memory `shared_info`, `increase_core_file_limit()`, child pkey manipulation and crash, core-file discovery via `core_pattern`, and ELF note parsing in `check_core_file()`. Integration role: cross-checks ptrace/core-dump exposure of pkey state, not just live ptrace behavior. Risks/study notes: mutates `/proc/sys/kernel/core_pattern`, assumes ELF64 PPC64 core layout, and depends on sufficient privilege to adjust core settings.

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/perf-hwbreak.c`
Purpose: large functional test for perf hardware watchpoints, including read/write modes, `exclude_user`, DAWR-sized ranges, systemwide mode, overlap behavior, and multiple simultaneous watchpoints. Important symbols/config: perf breakpoint attr helpers, `breakpoint_test()/dawr_supported()`, `runtestsingle()`, `runtest_dar_outside()`, multi-DAWR/systemwide helpers, and ptrace-based `get_nr_wps()`. Integration role: comprehensive perf-side breakpoint regression suite complementary to ptrace hwbreak tests. Risks/study notes: many helpers `exit()` on failure instead of returning through the harness, exact count assertions are sensitive to kernel semantics, and systemwide mode raises `RLIMIT_NOFILE`.

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-gpr.S`
Purpose: assembly helper that loads child GPR/FPR state from caller-provided buffers, waits for the parent, then stores registers back for validation. Important symbols/config: `gpr_child_loop`, `PUSH_BASIC_STACK/POP_BASIC_STACK`, `OP_REGS`, `PPC_LL/PPC_STL`, and explicit save/restore of non-volatile GPRs. Integration role: controlled register-state fixture for the GPR/FPR ptrace test. Risks/study notes: assumes imported `basic_asm.h` stack/layout macros match the calling convention and buffer layout used by the C test.

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-gpr.c`
Purpose: live ptrace test for reading and writing GPR/FPR state in a child. Important symbols/config: shared-memory flags, randomized register values from `rand_reg()`, `trace_gpr()` using `show_gpr/show_fpr/peek_fprs/write_gpr/write_fpr/poke_fprs`, and child execution through `gpr_child_loop()`. Integration role: end-to-end ptrace register-access coverage for normal execution context. Risks/study notes: depends on helper APIs from `ptrace.h/reg.h` not shown here, and the randomized values make failures less reproducible unless the printed seed is preserved.

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-gpr.h`
Purpose: shared constants and validation helpers for GPR/FPR ptrace tests. Important symbols/config: sample scalar/FPR constants plus `validate_gpr()`, `validate_fpr()`, and `validate_fpr_double()`. Integration role: keeps register-value checks simple and reusable across normal and TM ptrace tests. Risks/study notes: like `child.h`, this header defines non-`static` functions directly, which would cause duplicate symbols if linked into one binary from multiple TUs.

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-hwbreak.c`
Purpose: ptrace-side hardware breakpoint test covering legacy `PTRACE_SET_DEBUGREG`, `PPC_PTRACE_SETHWDEBUG` exact/range modes, kernel-access-to-userspace cases, DAWR-sized ranges, and multi-watchpoint setups. Important symbols/config: `glvar`, `big_var`, `gstruct`, helper workload `test_workload()`, `check_success()`, breakpoint builders, and numerous specific test functions. Integration role: counterpart to perf watchpoint testing, focused on ptrace semantics and stop addresses. Risks/study notes: many helpers `exit(-1)` on error, tests depend on stop `si_addr` falling within aligned ranges, and 8xx gets special handling because trap semantics differ.

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-perf-asm.S`
Purpose: tiny assembly fixtures used to test interaction between perf watchpoints and ptrace watchpoints. Important symbols/config: `same_watch_addr_child` with labeled `same_watch_addr_load/trap`, and `perf_then_ptrace_child` with back-to-back `ld` instructions labeled `load1/load2/trap`. Integration role: gives the C test precise PCs to compare against when distinguishing before-execute ptrace semantics from after-execute perf semantics. Risks/study notes: correctness depends on each instruction staying exactly where the C test expects.

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-perf-hwbreak.c`
Purpose: validates perf and ptrace watchpoints interacting on the same or adjacent instructions, especially before-execute vs after-execute semantics. Important symbols/config: raw ptrace syscall wrappers, perf watchpoint setup, `same_watch_addr_test()`, `perf_then_ptrace_test()`, and precise PC management with `ptrace_getreg_pc()/ptrace_setreg_pc()`. Integration role: high-value semantic regression test for two breakpoint subsystems coexisting. Risks/study notes: requires at least two data watchpoints for the second scenario and is very sensitive to exact instruction addresses from the asm helper.

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-pkey.c`
Purpose: live ptrace test for reading AMR/IAMR/UAMOR and for validating which writes are accepted or rejected. Important symbols/config: `shared_info` with expected/invalid register images, child pkey allocation and AMR writes, parent `ptrace_read_regs()/ptrace_write_regs()` against `NT_PPC_PKEY`, and semaphore-based sync from `child.h`. Integration role: complements `core-pkey.c` by checking live ptrace access control. Risks/study notes: IAMR/UAMOR writes are expected to fail even if values are valid, so this is checking policy as much as mechanism.

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-syscall.c`
Purpose: tests `PTRACE_SYSEMU`, `PTRACE_GETREGS`, and `PTRACE_SETREGS` around syscall restart and syscall injection. Important symbols/config: PowerPC field aliases (`user_syscall_nr`, `user_arg*`, `user_ip`), local `PTRACE_SYSEMU` value, and `test_ptrace_syscall_restart()` that rewinds `nip` and swaps `gettid` for `getpid`. Integration role: verifies ptrace syscall-stop semantics on PowerPC, adapted from the x86 test. Risks/study notes: assumes PowerPC `pt_regs` field mapping and 4-byte instruction rewind; any arch ABI change would break it.

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-tar.c`
Purpose: ptrace read/write test for TAR, PPR, and DSCR special registers. Important symbols/config: child writes `SPRNs` directly, shared-memory flags coordinate parent reads/writes, and `trace_tar()/trace_tar_write()` use helper APIs from `ptrace.h`. Integration role: targeted special-register ptrace coverage for ISA 2.07+ hardware. Risks/study notes: busy-wait shared memory is simple but crude; behavior depends on visible `SPRN_*` access helpers from external headers.

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-tar.h`
Purpose: constants, status strings, and validator for TAR/PPR/DSCR tests. Important symbols/config: `TAR_*`, `DSCR_*`, `PPR_*`, string labels, and `validate_tar_registers()`. Integration role: shared expectations for the tar test family. Risks/study notes: it defines global string pointers and a non-`static` function in the header, which only works cleanly because these tests are built into separate binaries.

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-tm-gpr.c`
Purpose: ptrace test for GPR/FPR access inside a transactional-memory checkpointed context. Important symbols/config: inline asm transaction in `tm_gpr()`, checkpoint vs live register loads, `trace_tm_gpr()` reading both normal and checkpointed GPR/FPR state and then writing checkpointed replacements. Integration role: validates TM-specific ptrace register views and mutation paths. Risks/study notes: requires real HTM support and skips synthetic HTM; failures can come from TM state transitions as much as ptrace.

## `sources/bpf-next/tools/testing/selftests/powerpc/ptrace/ptrace-tm-spd-gpr.c`
Purpose: ptrace test for GPR/FPR access while a transaction is suspended. Important symbols/config: `tm_spd_gpr()` uses `tbegin`, `tsuspend`, helper `wait_parent()`, and checkpoint/live register patterns; `trace_tm_spd_gpr()` verifies suspended live state vs checkpointed state before modifying checkpointed regs. Integration role: complements `ptrace-tm-gpr.c` by covering the suspended-transaction register model. Risks/study notes: synchronization and TM suspend/resume ordering are delicate, so flakes here would merit checking both ptrace and TM runtime assumptions.
