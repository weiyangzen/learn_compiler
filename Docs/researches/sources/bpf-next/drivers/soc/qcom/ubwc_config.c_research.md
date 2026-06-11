# Research: sources/bpf-next/drivers/soc/qcom/ubwc_config.c

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/qcom/ubwc_config.c`
Purpose: Static SoC-to-UBWC capability database exported as `qcom_ubwc_config_get_data()`.

Important symbols/configuration: Many `static const struct qcom_ubwc_cfg_data` instances encode encoder/decoder version, swizzle levels, bank spread, highest bank bit, and macrotile mode per SoC. `qcom_ubwc_configs[]` maps machine compatibles to those structs. `qcom_ubwc_config_get_data()` uses `of_machine_get_match_data()` and returns `ERR_PTR(-EINVAL)` if no match exists.

Dependencies/integration: Depends on `<linux/soc/qcom/ubwc.h>` ABI and machine-compatible matching rather than per-device probing.

Risks/study notes: This is effectively ABI/config data, so wrong `highest_bank_bit` or version fields can corrupt clients system-wide. Several entries have TODO comments for LPDDR4 variants, so the database intentionally encodes approximations. Some platforms intentionally expose “no UBWC” with only `highest_bank_bit`.
