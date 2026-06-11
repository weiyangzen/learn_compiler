# Research: sources/bpf-next/drivers/soc/qcom/llcc-qcom.c

Source group: `group-003291-701ffe27742e`
Grouped report: `Docs/researches/groups/group-003291-701ffe27742e_research.md`

## `sources/bpf-next/drivers/soc/qcom/llcc-qcom.c`
- Qualcomm LLCC platform driver plus exported slice-management API. The file has two roles: a large static SoC configuration database (`struct llcc_slice_config` arrays and `qcom_llcc_config`/`qcom_sct_config` tables), and runtime programming/activation of cache slices via regmap-backed MMIO.
- Important symbols: `llcc_slice_getd()`, `llcc_slice_activate()`, `llcc_slice_deactivate()`, `llcc_get_slice_id()`, `llcc_get_slice_size()`, `qcom_llcc_probe()`. The global singleton `drv_data` gates all exported APIs and makes LLCC effectively a single-system instance.
- Configuration is version-sensitive. Older HW uses `ATTR0/1/2` and fixed legacy register offsets; v6+ switches to per-field register-offset tables (`llcc_v6_reg_offset`) and grouped-slice metadata (`parent_slice_id`, `ATTR2_PARENT_SCID_MASK`, `ATTR2_IN_A_GROUP_MASK`). `qcom_llcc_get_cfg_index()` can pick among multiple configs using the `"multi-chan-ddr"` nvmem cell.
- Dependencies/integration: Linux `regmap`, DT match data, optional nvmem, optional EDAC child device registration (`qcom_llcc_edac`), and public descriptors from `<linux/soc/qcom/llcc-qcom.h>`. Probe builds per-slice descriptors, programs hardware, optionally auto-activates selected slices, then exposes slice lookup/activation to other drivers.
- Risks/study notes: the file is table-heavy and correctness depends on exact per-SoC bitmasks and capacity scaling by `num_banks`; mistakes here are hardware-behavior bugs, not compile-time failures. `_qcom_llcc_cfg_program_v6()` collapses any `llcc_slice_getd()` error to `-EINVAL` via `PTR_ERR_OR_ZERO(desc)` check, losing detail. `llcc_slice_putd()` is intentionally a no-op API surface. The version split at `LLCC_VERSION_4_1_0_0` and `LLCC_VERSION_6_0_0_0` is the main path to trace when studying behavior.
