# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_dio_fixed_vs_pe_retimer.c

Source group: `group-001434-2ae637f323b3`
Grouped report: `Docs/researches/groups/group-001434-2ae637f323b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_dio_fixed_vs_pe_retimer.c`
- Purpose: specialized DIO HWSS for links behind a fixed-VS/PE retimer, adding vendor retimer programming around DP link output and test patterns.
- Important symbols: `dp_dio_fixed_vs_pe_retimer_lane_cfg_to_hw_cfg`, `dp_dio_fixed_vs_pe_retimer_exit_manual_automation`, override path `set_dio_fixed_vs_pe_retimer_dp_link_test_pattern_override`, and alternate singleton `dio_fixed_vs_pe_retimer_link_hwss`.
- Dependencies: reuses base DIO helpers from `link_hwss_dio.c`, uses `link_srv->configure_fixed_vs_pe_retimer`, and gates behavior on `DP_128b_132b_SUPPORTED`.
- Integration role: selected when `requires_fixed_vs_pe_retimer_dio_link_hwss()` matches `chip_caps`; it preserves normal DIO sequencing but injects retimer-specific register writes.
- Risks: vendor command streams are opaque magic byte arrays; correctness depends on exact ordering and current test-pattern state. A `TODO` notes USB-C orientation is ignored in lane config.
- Study notes: the override only handles `DP_TEST_PATTERN_80BIT_CUSTOM` with a hard-coded custom pattern and `DP_TEST_PATTERN_D102`; everything else falls back to plain DIO behavior.
