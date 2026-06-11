# Research: sources/bpf-next/drivers/pps/generators/pps_gen_tio.c

Source group: `group-003112-71a1b02a8778`
Grouped report: `Docs/researches/groups/group-003112-71a1b02a8778_research.md`

## `sources/bpf-next/drivers/pps/generators/pps_gen_tio.c`
Purpose: Intel Time-Aware IO PPS generator using ART-related hardware compare registers and an hrtimer to schedule upcoming edges safely ahead of time. Important symbols: `struct pps_tio`, register helpers for `TIOCTL/TIOCOMPV/TIOEC`, `pps_generate_next_pulse()`, `hrtimer_callback()`, `pps_tio_gen_enable()`, and ACPI-matched platform probe/remove.

Dependencies/integration: depends on ART/TSC feature presence, `ktime_real_to_base_clock(CSID_X86_ART, ...)`, MMIO resources, the generator core, and CLOCK_REALTIME hrtimers. Risks/study notes: missed hardware events disable the generator and raise `PPS_GEN_EVENT_MISSEDPULSE`; enable logic assumes ART-based time translation is available; compare values are programmed half a second apart with an early safety margin and a small hardware delay compensation constant.
