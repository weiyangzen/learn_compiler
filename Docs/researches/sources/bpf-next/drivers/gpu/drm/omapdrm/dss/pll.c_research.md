# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/dss/pll.c

Source group: `group-001757-72868dae4e3d`
Grouped report: `Docs/researches/groups/group-001757-72868dae4e3d_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/pll.c`
Generic DSS PLL framework: registration, lookup by name/source, common enable/disable/config storage, PLL search/calculation helpers, wait/poll logic, and type-A/type-B register programming. Important symbols are `dss_pll_register()`, `dss_pll_enable()`, `dss_pll_calc_a()/calc_b()`, `dss_pll_write_config_type_a()/type_b()`, and hardware lock/reset wait helpers. It depends on abstract `dss_pll`, `dss_pll_hw`, regulator/clock APIs, and raw register access; integration role is to provide reusable PLL math and programming used by HDMI and video PLL backends. Risks: clock math is hardware-constraint sensitive, and the wait/lock logic includes errata-specific branches that are easy to break.
