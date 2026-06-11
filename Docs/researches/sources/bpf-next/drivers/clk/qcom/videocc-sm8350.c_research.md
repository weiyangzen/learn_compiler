# Research: sources/bpf-next/drivers/clk/qcom/videocc-sm8350.c

Source group: `group-001162-7eba49297c5c`
Grouped report: `Docs/researches/groups/group-001162-7eba49297c5c_research.md`

## `sources/bpf-next/drivers/clk/qcom/videocc-sm8350.c`
Purpose: SM8350/SC8280XP VideoCC driver supporting compatible-specific register/frequency differences on top of a dual-PLL design.

- Important symbols: alternate VCO tables and freq tables for `sc8280xp`; probe mutates `cmd_rcgr`, halt registers, PLL VCO tables, and freq tables when the compatible is `qcom,sc8280xp-videocc`; `video_cc_ahb_clk_src`, sleep/xo sources, four GDSCs, resets.
- Dependencies: QCOM clock framework, runtime PM, OF compatible checks, dt-bindings for clocks and resets.
- Integration role: one source file services two close hardware variants by patching global descriptors before `qcom_cc_really_probe()`.
- Risks: probe-time mutation of file-scope globals is non-reentrant and assumes one instance; variant-specific register offsets are hard-coded magic numbers; critical always-on clocks are enabled imperatively rather than declared in metadata.
- Study notes: useful example of pre-registration descriptor mutation for compatible variants in Qualcomm clock drivers.
