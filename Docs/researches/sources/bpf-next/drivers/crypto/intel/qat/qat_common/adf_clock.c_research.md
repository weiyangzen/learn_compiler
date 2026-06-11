# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_clock.c

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_clock.c`
Clock/frequency measurement helper. It compares firmware timestamps from `adf_get_fw_timestamp()` against wall-clock intervals with retry thresholds to derive AE frequency, then clamps to device-specific min/max in `adf_dev_measure_clock()`. Dependencies are admin messaging and time helpers. Integration role: older gen2 devices use it to replace nominal clock values with measured ones. Risk/study note: accuracy is intentionally approximate and sensitive to admin-message latency; out-of-range results are silently clamped with only a warning.
