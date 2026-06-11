# Research: sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_pm.c

Source group: `group-002214-ba4448a030d1`
Grouped report: `Docs/researches/groups/group-002214-ba4448a030d1_research.md`

## `sources/bpf-next/drivers/media/platform/samsung/s5p-mfc/s5p_mfc_pm.c`
Power-management wrapper around runtime PM and clocks for the MFC block. `s5p_mfc_init_pm()` resolves clock handles from variant metadata, enables runtime PM, and optionally selects the first clock as a software gate; `s5p_mfc_power_on()/power_off()` manage full prepare/enable and runtime-PM refcounts, while `s5p_mfc_clock_on()/clock_off()` toggle the gate during short hardware accesses. Integration role is foundational for all register I/O and job execution. Risks: `clk_enable/disable` are used for the gate while `clk_prepare_enable/disable_unprepare` are used for the full clock set, so callers must respect the intended nesting; failures in mid-enable unwind manually and depend on `num_clocks` ordering.
