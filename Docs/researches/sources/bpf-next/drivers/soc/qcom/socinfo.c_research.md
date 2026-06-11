# Research: sources/bpf-next/drivers/soc/qcom/socinfo.c

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/qcom/socinfo.c`
Purpose: Registers Qualcomm SoC identity with the generic `soc_device` interface and, under `CONFIG_DEBUG_FS`, exposes parsed SMEM socinfo/image-version data.

Important symbols/configuration: Huge `soc_id[]` table maps DT/SMEM numeric IDs to product names. `socinfo_machine()` performs linear lookup. `qcom_socinfo_probe()` reads `SMEM_HW_SW_BUILD_ID`, sets `family`, `machine`, `soc_id`, `revision`, optional `serial_number`, registers the SoC, seeds entropy with the raw SMEM blob, and initializes debugfs. `socinfo_debugfs_init()` conditionally decodes fields by `info->fmt` version via fallthrough switch, and also publishes image version tables (`SMEM_IMAGE_VERSION_TABLE`, `_2`).

Dependencies/integration: Uses Qualcomm SMEM ABI (`struct socinfo` from `<linux/soc/qcom/socinfo.h>`), sysfs SoC bus, debugfs, and `dt-bindings/arm/qcom,ids.h` constants.

Risks/study notes: The debugfs parser relies on `info_size` bounds only for some variable-offset arrays; fixed-field access assumes the struct layout version is valid. Image-version enumeration switches tables at index 32 and does minimal error handling after the first fetch. `socinfo_machine()` is O(n); acceptable at probe, but table maintenance is error-prone.
