# Research: sources/bpf-next/drivers/mfd/ucb1x00-ts.c

Source group: `group-002297-196fcff7733e`
Grouped report: `Docs/researches/groups/group-002297-196fcff7733e_research.md`

## `sources/bpf-next/drivers/mfd/ucb1x00-ts.c`
Purpose: Input driver for resistive touchscreens attached to UCB1x00 chips. It uses the UCB ADC and touchscreen control register to sample X, Y, and pressure, then reports Linux input events.

Important symbols/configuration:
- `struct ucb1x00_ts` carries the input device, parent `ucb1x00`, IRQ/thread state, calibration-like `x_res`/`y_res`, and `adcsync` mode.
- Sampling helpers:
  - `ucb1x00_ts_mode_int()` configures pen-detect interrupt mode.
  - `ucb1x00_ts_read_pressure()`, `ucb1x00_ts_read_xpos()`, `ucb1x00_ts_read_ypos()`, `ucb1x00_ts_read_xres()`, `ucb1x00_ts_read_yres()` drive panel plates and issue ADC reads.
  - Several paths special-case `machine_is_collie()` and `COLLIE_TC35143_GPIO_TBL_CHK`.
- `ucb1x00_thread()` is the worker kthread: wait for pen IRQ, read coordinates/pressure under ADC lock, report events, and re-enable IRQs.
- `module_param(adcsync, int, 0444)` selects synchronous ADC conversions when hardware wiring supports LCD sync.

Dependencies and integration role:
- Depends on the UCB1x00 core exported ADC/register helpers, Linux input subsystem, kthreads/freezer support, and legacy machine-specific headers.
- Registers as another internal `ucb1x00_driver` child under the UCB core.

Risks:
- Touch filtering is intentionally absent; noisy/raw samples are sent directly to userspace.
- The pen-down logic is polarity/platform dependent and partly hard-coded via `machine_is_collie()`.
- `ABS_PRESSURE` is declared with min/max `0,0`, so pressure is reported but not scaled meaningfully in input metadata.
- Open path samples `x_res`/`y_res` twice across lifecycle; these values are used as ABS axis maxima and may vary with hardware/conditions.

Study notes:
- This shows an older input-driver pattern: IRQ merely wakes a kthread, and the kthread owns slow ADC transactions.
- The comment block makes the analog timing assumptions explicit; the repeated `udelay(55)`s are hardware-settling delays, not arbitrary sleeps.
