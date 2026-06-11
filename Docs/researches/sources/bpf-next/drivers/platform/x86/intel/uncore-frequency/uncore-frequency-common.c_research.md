# Research: sources/bpf-next/drivers/platform/x86/intel/uncore-frequency/uncore-frequency-common.c

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/uncore-frequency/uncore-frequency-common.c`
Shared uncore-frequency sysfs layer that creates the `intel_uncore_frequency` root, manages per-domain/package attribute groups, and delegates actual hardware access to backend-provided `uncore_read`/`uncore_write` callbacks. Important symbols are `struct uncore_data`, `uncore_freq_common_init()`, `uncore_freq_add_entry()`, and the dynamic attribute setup for frequency and effective-latency-control knobs; dependencies are CPU sysfs root, IDA, and whatever backend registers the callbacks. Risks/study notes: callback pointers are global, so multiple backend initializations overwrite one another; attribute exposure is capability-probed by calling the backend read path, and boolean parsing for `elc_high_threshold_enable` writes through a casted `unsigned int` buffer.
