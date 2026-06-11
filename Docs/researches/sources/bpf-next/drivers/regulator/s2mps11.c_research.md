# Research: sources/bpf-next/drivers/regulator/s2mps11.c

Source group: `group-003132-4d4b891def3e`
Grouped report: `Docs/researches/groups/group-003132-4d4b891def3e_research.md`

## `sources/bpf-next/drivers/regulator/s2mps11.c`
- Purpose: multi-PMIC Samsung regulator driver handling a wide family (`S2MPG10/11`, `S2MPS11/13/14/15`, `S2MPU02/05`) in one source file.
- Key symbols/config: `s2mps11_info` stores device type, shared ramp settings, and suspend-state bitmap; `s2mpg10_regulator_desc` extends `regulator_desc` with external-control metadata; large macro blocks generate per-family descriptor arrays, including linear ranges, ramp tables, and alternate ops arrays for standard vs external-control rails.
- Dependencies/integration/risk notes: depends heavily on Samsung MFD headers, DT bindings, regmap, GPIO descriptors, and regulator parse callbacks; `s2mps11_pmic_probe()` selects the correct descriptor set by `platform_device_id`, duplicates S2MPG1x descriptors so DT parsing can mutate them, then post-processes external-control rails with `s2mps11_handle_ext_control()`; biggest risks are complexity and hidden cross-coupling: shared ramp registers across multiple bucks, DT-driven mutation of descriptor ops via pointer arithmetic (`++desc.ops`), family-specific suspend semantics, and a very large macro surface that is easy to misconfigure.
