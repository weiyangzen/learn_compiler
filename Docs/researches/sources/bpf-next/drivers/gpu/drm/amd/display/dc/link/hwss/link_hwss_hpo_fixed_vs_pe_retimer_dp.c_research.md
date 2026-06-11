# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_hpo_fixed_vs_pe_retimer_dp.c

Source group: `group-001434-2ae637f323b3`
Grouped report: `Docs/researches/groups/group-001434-2ae637f323b3_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_hpo_fixed_vs_pe_retimer_dp.c`
- Purpose: HPO DP specialization for fixed-VS/PE retimer links, adding retimer FFE programming and square-pattern override logic on top of HPO DP HWSS.
- Important symbols: `dp_hpo_fixed_vs_pe_retimer_set_tx_ffe`, `dp_hpo_fixed_vs_pe_retimer_program_override_test_pattern`, `set_hpo_fixed_vs_pe_retimer_dp_link_test_pattern`, and singleton `hpo_fixed_vs_pe_retimer_dp_link_hwss`.
- Dependencies: builds on HPO DP and DIO retimer helpers; uses `configure_fixed_vs_pe_retimer`, HPO link encoder FFE control, and current/pending DP test-pattern state.
- Integration role: selected through `requires_fixed_vs_pe_retimer_hpo_link_hwss()` for DP2/HPO links that also require the retimer workaround path.
- Risks: heavy reliance on magic vendor tables and pattern-state transitions. `msleep(50)` after most test-pattern changes is a timing dependency that can hide sequencing issues.
- Study notes: this file is the HPO analog of the DIO retimer specialization, but it also remaps square-wave test patterns to `PRBS31` on hardware plus retimer-side override programming.
