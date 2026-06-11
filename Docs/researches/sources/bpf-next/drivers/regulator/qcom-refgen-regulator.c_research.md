# Research: sources/bpf-next/drivers/regulator/qcom-refgen-regulator.c

Source group: `group-003129-268ded259fe4`
Grouped report: `Docs/researches/groups/group-003129-268ded259fe4_research.md`

## `sources/bpf-next/drivers/regulator/qcom-refgen-regulator.c`
- Purpose: MMIO-backed platform driver for Qualcomm REFGEN regulators, supporting two hardware variants with different enable sequences.
- Important symbols: `sdm845_refgen_desc` uses custom enable/disable/is-enabled routines touching `BIAS_EN` and `BG_CTRL`; `sm8250_refgen_desc` uses standard regmap enable bits in `PWRDWN_CTRL5`.
- Dependencies/integration: OF match on `qcom,sdm845-refgen-regulator` or `qcom,sm8250-refgen-regulator`, MMIO regmap (`32-bit regs, stride 4`), regulator init data from the device node.
- Configuration behavior: regulator is enable-only in visible source; no voltage selection is exposed. Enable time is fixed at 5 units for both variants.
- Risks: SDM845 custom enable/disable/is_enabled paths ignore regmap return values, so I/O failures are silently dropped and `is_enabled` can misreport if reads fail.
- Study notes: this file is intentionally small; the variant-specific behavior is entirely in the descriptor choice, not in probe-time mutation.
