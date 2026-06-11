# Research: sources/bpf-next/drivers/clk/qcom/gxclkctl-kaanapali.c

Source group: `group-001157-4c3f638a6a3c`
Grouped report: `Docs/researches/groups/group-001157-4c3f638a6a3c_research.md`

## `sources/bpf-next/drivers/clk/qcom/gxclkctl-kaanapali.c`
- Purpose: minimal driver for GX clock-control power-domain exposure on Kaanapali/Glymur/SM8750-class hardware.
- Important symbols: only `gx_clkctl_gx_gdsc` is modeled; `gx_clkctl_kaanapali_desc` has no clocks or resets, just GDSCs and `use_rpm = true`.
- Dependencies: depends on `common.h` QCOM CC helpers and `gdsc.h`; DT bindings supply the exported GDSC index.
- Integration role: `qcom_cc_probe()` registers a one-domain controller so other GPU pieces can reference the GX power domain even though this block does not publish clock nodes.
- Risks: extremely thin modeling means any future GXCLKCTL clocks or resets would require ABI expansion; correctness hinges entirely on the GDSC register layout and `gdsc_gx_do_nothing_enable` policy.
- Study notes: useful contrast against full GPUCC drivers: sometimes the QCOM CC framework is used purely as a power-domain wrapper.
