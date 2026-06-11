# Research: sources/bpf-next/drivers/ptp/ptp_dfl_tod.c

Source group: `group-003113-d4e34b6b902b`
Grouped report: `Docs/researches/groups/group-003113-d4e34b6b902b_research.md`

## `sources/bpf-next/drivers/ptp/ptp_dfl_tod.c`
Purpose: PHC driver for Intel FPGA DFL ToD hardware feature.

Important symbols/configuration: register map macros for time, period, fine/coarse adjustment, and drift adjustment; `struct dfl_tod` holds MMIO base, spinlock, and PTP registration; `dfl_tod_clock_ops` exposes `adjfine`, `adjtime`, `gettimex64`, and `settime64`.

Dependencies: depends on DFL bus APIs, MMIO polling helpers, PTP kernel API, and bitfield helpers.

Integration role: registers one PTP clock per discovered DFL ToD feature and translates generic PTP operations into MMIO register programming under `tod_lock`.

Risks: fine adjustment math derives rate/period from hardware frequency and reduces numerator/denominator until register widths fit; coarse adjustment reads current time and rewrites absolute time, so caller-visible atomicity depends on the register snapshot semantics described in comments.

Study notes: the two adjustment strategies are the key: `dfl_tod_adjust_fine()` programs drift, while `dfl_tod_adjust_time()` chooses between bounded in-hardware period perturbation and coarse rewrite.
