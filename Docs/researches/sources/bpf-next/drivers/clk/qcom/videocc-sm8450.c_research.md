# Research: sources/bpf-next/drivers/clk/qcom/videocc-sm8450.c

Source group: `group-001162-7eba49297c5c`
Grouped report: `Docs/researches/groups/group-001162-7eba49297c5c_research.md`

## `sources/bpf-next/drivers/clk/qcom/videocc-sm8450.c`
Purpose: SM8450/SM8475 VideoCC driver using the newer `qcom_cc_probe()` path with driver data for PLLs and critical clocks.

- Important symbols: Lucid Evo/OLE PLL configs; `video_cc_sm8450_driver_data` advertises `alpha_plls` and `clk_cbcrs`; `use_rpm = true` moves power-management handling into the common probe path; GDSCs include parent relationships (`mvs0` depends on `mvs0c`, etc.).
- Dependencies: QCOM common probe framework, alpha PLL/RCG/branch/divider/reset/GDSC helpers.
- Integration role: the file mainly declares topology and metadata; `probe()` only swaps PLL register layouts/configs for SM8475 and delegates initialization to `qcom_cc_probe()`.
- Risks: compatible-based mutation of shared static PLL structs; clock arrays omit always-on clocks as exported nodes, relying instead on `clk_cbcrs`; correctness depends heavily on common-framework handling of `driver_data`.
- Study notes: this is the “descriptor + common probe” evolution of earlier manual probe logic.
