# Research: sources/bpf-next/drivers/regulator/wm8350-regulator.c

Source group: `group-003134-906e63c46c7f`
Grouped report: `Docs/researches/groups/group-003134-906e63c46c7f_research.md`

## `sources/bpf-next/drivers/regulator/wm8350-regulator.c`
- Purpose: large WM8350 PMIC regulator driver covering DCDC1-6, LDO1-4, ISINKA/B, plus exported helper APIs for slots, flash/current-sink setup, and LED/regulator instantiation.
- Key symbols/config: static `wm8350_reg[]` defines all regulator descriptors; DCDC1/3/4/6 use `wm8350_dcdc_ops` with mode/suspend voltage support, DCDC2/5 have restricted ops, LDOs use linear ranges, and ISINKs use custom enable sequencing plus current-limit tables.
- Integration, risks, study notes: probe expects the platform device itself to carry both init data and a `struct wm8350 *` driver datum, then registers the matching descriptor and hooks a per-regulator IRQ via `wm8350_register_irq()`; visible bug risk: probe never calls `platform_set_drvdata(pdev, rdev)`, but remove expects `platform_get_drvdata(pdev)` to return an `rdev`, so teardown can dereference NULL/garbage.
