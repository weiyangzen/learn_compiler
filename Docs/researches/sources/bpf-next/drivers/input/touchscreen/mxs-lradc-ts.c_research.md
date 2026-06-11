# Research: sources/bpf-next/drivers/input/touchscreen/mxs-lradc-ts.c

Source group: `group-002035-f7e73b7adfaf`
Grouped report: `Docs/researches/groups/group-002035-f7e73b7adfaf_research.md`

## `sources/bpf-next/drivers/input/touchscreen/mxs-lradc-ts.c`
Purpose: complex LRADC-based touchscreen state machine for Freescale MXS SoCs, using virtual channels, plate switching, oversampling, pressure estimation, and delayed hardware triggers. Important symbols/config: `cur_plate` drives the state machine (`TOUCH`, `SAMPLE_Y`, `SAMPLE_X`, `SAMPLE_PRESSURE`, `SAMPLE_VALID`); `mxs_lradc_prepare_*()` rewires plate biases and starts conversions; `mxs_lradc_read_ts_pressure()` derives pressure from two measurements; DT properties `fsl,lradc-touchscreen-wires`, `fsl,ave-ctrl`, `fsl,ave-delay`, and `fsl,settling` tune hardware behavior. Dependencies/integration: parent `mxs-lradc` MFD data/MMIO, platform IRQ names, input core open/close, and spinlock-protected IRQ-time state transitions. Risks/study notes: hardware behavior is encoded directly in plate-control comments and bit patterns, so this is mostly a protocol/state-machine file rather than a normal bus driver; pressure calculation and re-trigger timing are sensitive to SoC variant; probe loops over three IRQ names and maps them through OF, which is unusual and worth checking when tracing interrupt setup.
