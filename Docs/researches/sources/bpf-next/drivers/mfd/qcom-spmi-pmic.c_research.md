# Research: sources/bpf-next/drivers/mfd/qcom-spmi-pmic.c

Source group: `group-002293-768efe520d25`
Grouped report: `Docs/researches/groups/group-002293-768efe520d25_research.md`

## `sources/bpf-next/drivers/mfd/qcom-spmi-pmic.c`
- Purpose: generic Qualcomm SPMI PMIC core that discovers PMIC revision/subtype information and populates child devices for many PMIC compatibles.
- Important symbols/config: `struct qcom_spmi_dev` stores `num_usids` and cached `struct qcom_spmi_pmic`; `pmic_spmi_id_table[]` maps compatibles to 1- or 2-USID PMIC layouts; revision registers are `PMIC_REV2/3/4`, `PMIC_TYPE`, `PMIC_SUBTYPE`, optionally `PMIC_FAB_ID`.
- Dependencies: SPMI, regmap over SPMI-ext, OF platform population, and the public consumer header `<soc/qcom/qcom-spmi-pmic.h>`.
- Integration role: the base USID reads and caches revision info; secondary USIDs locate the base sibling device via DT `reg` values and copy its cached PMIC metadata; `qcom_pmic_get()` exposes that cached identity to child function drivers.
- Risks: multi-USID discovery depends on DT sibling ordering and registration timing, so secondary functions can legitimately defer probe; only 1- or 2-USID devices are supported by the helper logic; a wrong compatible makes the exported PMIC identity misleading.
- Study notes: `qcom_pmic_get()` is the main ABI here; it validates that a consumer really sits under a matching PMIC parent and returns the cached revision structure instead of rereading hardware.
