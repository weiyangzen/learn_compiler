# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu_frac.c

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu_frac.c`
Purpose: helper routines for the simple two-rate fractional mode used by some PLLs. Important symbols/config: fractional mode is represented by an enable bit, a select bit, and exactly two legal rates; helpers expose enable/disable/status, exact-rate matching, reading, and setting with optional lock wait. Dependencies/integration: consumed by `ccu_mult` and `ccu_nm` implementations when `CCU_FEATURE_FRACTIONAL` is set. Risks/study notes: enable polarity is inverted here (`enabled` when the hardware enable bit is cleared), and unsupported rates hard-fail rather than approximating.
