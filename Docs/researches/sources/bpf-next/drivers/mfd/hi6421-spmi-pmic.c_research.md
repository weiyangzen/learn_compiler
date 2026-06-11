# Research: sources/bpf-next/drivers/mfd/hi6421-spmi-pmic.c

Source group: `group-002289-b70520f02cff`
Grouped report: `Docs/researches/groups/group-002289-b70520f02cff_research.md`

## `sources/bpf-next/drivers/mfd/hi6421-spmi-pmic.c`
- Purpose: SPMI MFD core for HiSilicon Hi6421v600-style PMICs.
- Important symbols/config: `regmap_config` uses 16-bit register addresses, 8-bit values, and `fast_io`; two children are created: `"hi6421v600-irq"` and `"hi6421v600-regulator"`.
- Dependencies/integration: probe builds an SPMI regmap with `devm_regmap_init_spmi_ext()`, stores it as device drvdata, then registers children.
- Risks: no chip-ID/version validation is done here; correct compatible string is the only gating.
- Study notes: this is the SPMI sibling of the MMIO-backed HI6421 cores, with essentially no logic beyond regmap exposure and child instantiation.
