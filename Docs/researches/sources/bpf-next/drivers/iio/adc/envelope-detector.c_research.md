# Research: sources/bpf-next/drivers/iio/adc/envelope-detector.c

Source group: `group-001930-088e23a9107a`
Grouped report: `Docs/researches/groups/group-001930-088e23a9107a_research.md`

## `sources/bpf-next/drivers/iio/adc/envelope-detector.c`
Purpose: synthetic IIO device that estimates the peak level of an alternating input using a DAC output and comparator IRQ, effectively implementing a binary-search envelope detector in software.

Important symbols/configuration:
- `struct envelope` holds DAC channel handle, comparator IRQ settings, binary-search state (`high/low/level`), inversion mode, and compare interval.
- `envelope_detector_setup_compare()` drives the search: set a safe DAC value, clear the comparator latch, set the candidate DAC level, then schedule a delayed timeout to inspect whether comparator fired.
- `envelope_detector_comp_latch()` plus `envelope_detector_comp_isr()` implement a one-bit latched comparator event with IRQ disabling/re-enabling to avoid interrupt floods.
- User-tunable ext_info attributes: `invert` and `compare_interval`.

Dependencies and integration:
- Consumes another IIO channel named `"dac"` and assumes it is `IIO_VOLTAGE`.
- Uses `iio_write_channel_raw`, `iio_read_max_channel_raw`, and `iio_read_channel_scale` from the DAC provider.
- Comparator is an external IRQ line, with trigger polarity inverted dynamically when `invert` is changed.

Risks:
- The completion object is initialized once and never visibly reinitialized before each raw read; if a prior read completed, later `wait_for_completion()` may return immediately. That is a likely correctness bug unless completion semantics are reset elsewhere.
- Binary search accuracy and latency depend on `compare_interval`; too small risks false negatives, too large makes reads slow.
- IRQ trigger inversion assumes the opposite trigger type can be derived from the existing one; unusual IRQ configurations may not map cleanly.
- This is a virtual measurement device: correctness depends on analog comparator/DAC wiring and settling behavior not modeled in the driver.

Study notes:
- The driver is best understood as a small asynchronous state machine, not as a normal ADC driver.
- Focus on the comparator latch pattern and the binary-search termination rule (`high == low + 1`).
