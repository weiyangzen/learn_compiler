# Research: sources/bpf-next/drivers/reset/reset-qcom-pdc.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/reset-qcom-pdc.c`
- Purpose: Qualcomm PDC global reset controller backed by a single MMIO regmap register; exposes SoC-specific reset IDs from `qcom,sdm845-pdc-global` and `qcom,sc7280-pdc-global`.
- Key symbols: `qcom_pdc_reset_map` maps reset ID to bit index; `qcom_pdc_reset_desc` supplies reset table + register offset; `qcom_pdc_control_assert/deassert()` set/clear the bit with `regmap_update_bits()`.
- Dependencies/integration: depends on DT binding enums from `qcom,sdm845-pdc.h`, `regmap`, platform MMIO mapping, and Linux reset-controller core; `device_get_match_data()` selects descriptor from OF match.
- Risks/study notes: no explicit bounds checks beyond `rcdev.nr_resets`; semantics are active-high reset bits; only one register per SoC variant is modeled, so later SoCs likely extend by adding a new descriptor, not logic changes.
