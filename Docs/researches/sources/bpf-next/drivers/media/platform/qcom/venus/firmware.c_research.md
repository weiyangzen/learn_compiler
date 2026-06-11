# Research: sources/bpf-next/drivers/media/platform/qcom/venus/firmware.c

Source group: `group-002199-6bdee3383b0b`
Grouped report: `Docs/researches/groups/group-002199-6bdee3383b0b_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/venus/firmware.c`
- Purpose: firmware memory loading, secure/non-secure boot and shutdown, hardware reset sequencing, firmware version enforcement, and auxiliary firmware-device/IOMMU setup.
- Important symbols: `venus_boot()`, `venus_shutdown()`, `venus_set_hw_state()`, `venus_firmware_init()/deinit()`, `venus_firmware_check()`, `venus_firmware_cfg()`, `venus_load_fw()`, `venus_boot_no_tz()`, `venus_reset_cpu()`.
- Dependencies/integration: uses reserved memory, Qualcomm MDT loader, SCM PAS APIs, IOMMU mapping for non-TZ mode, and wrapper register programming from `hfi_venus_io.h`; this is the firmware lifecycle layer under `core.c`.
- Risks/study notes: secure and non-secure paths diverge significantly; `sys_get_prop_image_version()` elsewhere must populate `core->venus_ver` before min-version checks matter; the version parsing later relies on string formats hardcoded here and in message handling.
