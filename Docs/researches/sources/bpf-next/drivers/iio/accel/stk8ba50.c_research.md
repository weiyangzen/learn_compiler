# Research: sources/bpf-next/drivers/iio/accel/stk8ba50.c

Source group: `group-001924-83e469ee902f`
Grouped report: `Docs/researches/groups/group-001924-83e469ee902f_research.md`

## `sources/bpf-next/drivers/iio/accel/stk8ba50.c`
- Purpose: I2C IIO driver for the Sensortek STK8BA50 10-bit accelerometer with direct reads, scale/sample-rate control, IRQ-triggered buffers, and PM hooks.
- Important symbols: `stk8ba50_scale_table[]` maps register values to micro-scale outputs; `stk8ba50_samp_freq_table[]` maps bandwidth register values to sample rates; `stk8ba50_set_power()` toggles suspend/normal through `POWMODE`.
- Configuration/modeling: channels are 10-bit signed accel values stored in 16-bit words with `shift = 6`; default range is `+/-2g`, default sample rate is `1792 Hz`; interrupts are enabled/mapped during probe before optional trigger registration.
- Dependencies/integration: SMBus byte/word/block reads, IIO trigger/buffer core, optional IRQ polling trigger, and ACPI/I2C ID matching.
- Risks: the `STK8BA50_ACCEL_CHANNEL` macro looks malformed for `info_mask_shared_by_type` because the second `BIT(...)` line is not ORed inside the field initializer; if this mirrors upstream exactly, it is a code-quality red flag worth verifying. There is also a typo in `scan.timetamp`, harmless but indicative. Power transitions are not mutex-protected in all paths.
- Study notes: this driver is structurally similar to `stk8312.c`, but uses 16-bit word reads and shifted 10-bit data; compare the buffered fast path and trigger setup between the two.
