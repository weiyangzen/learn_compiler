# Research: sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/misc.c

Source group: `group-004661-f0b764a533cb`
Grouped report: `Docs/researches/groups/group-004661-f0b764a533cb_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/pmu/sampling_tests/misc.c`
Purpose: shared PMU sampling support: platform detection, raw-event field decode metadata, mmap sample-ring readers, interrupt-register extraction, threshold encoding, and generic-compat detection. Important symbols/config: global `pvr`, `platform_extended_mask`, `init_ev_encodes()`, `perf_get_platform_reg_mask()`, `check_pvr_for_sampling_tests()`, `event_sample_buf_mmap()`, `__event_read_samples()`, `get_intr_regs()`, `get_reg_value()`, `get_thresh_cmp_val()`, and `check_for_generic_compat_pmu()`. Integration role: core helper layer for nearly every sampling/MMCR test. Risks/study notes: `__event_read_samples()` uses `sizeof(header)` instead of `sizeof(*header)` but on 64-bit Power that happens to match the header size; `get_reg_value()` can shift by `register_bit_position - 1`, which is unsafe for low-numbered regs; successful `check_extended_regs_support()` leaks the opened perf fd.
