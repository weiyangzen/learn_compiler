# Research: sources/bpf-next/include/linux/ptp_clock_kernel.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/ptp_clock_kernel.h`
Purpose: primary in-kernel API for PTP hardware clocks. Important content includes `struct ptp_clock_request`, `struct ptp_system_timestamp`, large `struct ptp_clock_info` callback contract, event enum/union, helper math (`scaled_ppm_to_ppb`, `adjust_by_scaled_ppm`), and registration/event/index/worker APIs with config-dependent stubs. Integration is broad across PHC drivers, PPS, timecounter, device tree lookup, and optionally vclocks; risks are many callback variants with fallback behavior, locking expectations around pin lookup, and configuration differences between builtin/module/disabled builds.
