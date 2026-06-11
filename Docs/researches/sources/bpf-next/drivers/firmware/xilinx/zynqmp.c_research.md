# Research: sources/bpf-next/drivers/firmware/xilinx/zynqmp.c

Source group: `group-001301-c6092ad3f847`
Grouped report: `Docs/researches/groups/group-001301-c6092ad3f847_research.md`

## `sources/bpf-next/drivers/firmware/xilinx/zynqmp.c`
- Purpose: platform firmware driver for Xilinx/AMD ZynqMP, Versal, and Versal Net; exposes a large exported PM/firmware API surface, creates child devices, and publishes sysfs/debug hooks.
- Important symbols: `do_fw_call` indirection selects SMC vs HVC from DT `method`; `zynqmp_pm_invoke_fn()` and `zynqmp_pm_invoke_fw_fn()` pack PM arguments into SMCCC calls; `zynqmp_pm_ret_code()` maps firmware status to Linux errno.
- Feature/config handling: `feature_check_enabled`, `pm_api_features_map`, `ioctl_features`, and `query_features` cache PM feature availability; `__do_feature_check_call()` switches between `PM_FEATURE_CHECK` and `PM_API_FEATURES` by module ID; probe validates PM API and trustzone version and panics on too-old firmware.
- Integration role: provides exported helpers for clocks, resets, pinctrl, FPGA load/status, node power management, secure register access, notifier registration, shutdown, feature config, bootmode, and sysfs attributes (`ggs*`, `pggs*`, `shutdown_scope`, `health_status`, `feature_config_*`); also registers MFD child `zynqmp_power_controller` and optionally `xlnx_event_manager`.
- Risks/study notes: many wrappers write output from `ret_payload` without validating the caller’s pointer beyond some APIs; global caches/state (`sip_svc_version`, `pm_api_version`, feature hash table) are process-wide and mutable; `zynqmp_pm_set_sd_tapdelay()` explicitly documents a firmware API design flaw and works around it via unrestricted `PM_MMIO_WRITE`, which is security-sensitive.
