# Research: sources/bpf-next/drivers/clk/qcom/videocc-sm8750.c

Source group: `group-001162-7eba49297c5c`
Grouped report: `Docs/researches/groups/group-001162-7eba49297c5c_research.md`

## `sources/bpf-next/drivers/clk/qcom/videocc-sm8750.c`
Purpose: SM8750 VideoCC driver for a newer single-PLL video block, adding freerun clocks and a custom register-configuration callback.

- Important symbols: Taycan ELU PLL (`video_cc_pll0`), `clk_mem_branch`-based `video_cc_mvs0_freerun_clk`, `clk_sm8750_regs_configure()` which tweaks shifter-done fields and bit `0x9f24[0]`, and `video_cc_sm8750_driver_data` carrying critical CBCRs plus the register-configure hook.
- Dependencies: QCOM CC framework, alpha PLL, branch, memory-ack branch ops, divider/mux/reset/GDSC helpers.
- Integration role: uses `qcom_cc_probe()` with richer driver data; exports only MVS0/MVS0C hierarchy, not dual pipelines like earlier flagship parts.
- Risks: custom register writes are magic-number based and poorly self-describing; init is `subsys_initcall`/manual `platform_driver_register()` rather than `module_platform_driver()`, changing init timing; resets use terse initializers that depend on struct field ordering.
- Study notes: this file shows the newest pattern in the subset: fewer clocks, more metadata, and pre-probe hardware conditioning through `clk_regs_configure`.
