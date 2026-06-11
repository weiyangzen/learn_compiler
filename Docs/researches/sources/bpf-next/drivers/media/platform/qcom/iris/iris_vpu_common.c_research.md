# Research: sources/bpf-next/drivers/media/platform/qcom/iris/iris_vpu_common.c

Source group: `group-002199-6bdee3383b0b`
Grouped report: `Docs/researches/groups/group-002199-6bdee3383b0b_research.md`

## `sources/bpf-next/drivers/media/platform/qcom/iris/iris_vpu_common.c`
- Purpose: shared Iris VPU power, boot, interrupt, and frequency-management implementation across hardware variants, with platform specialization delegated through `struct vpu_ops`.
- Important symbols: `iris_vpu_boot_firmware()`, `iris_vpu_power_on()/power_off()`, `iris_vpu_prepare_pc()`, `iris_vpu35_vpu4x_power_{on,off}_controller()`, `iris_vpu3x_vpu4x_calculate_frequency()`, and register-local defines for control/status programming.
- Dependencies/integration: depends on `iris_core`, `iris_instance`, platform data (`core->iris_platform_data`), clock/power helpers, HFI ops (`sys_pc_prep`), and register offsets from `iris_vpu_register_defines.h`; this is the central bridge between platform descriptors and runtime hardware state transitions.
- Risks/study notes: many flows ignore some poll failures and still return success on shutdown-style paths; `iris_vpu_boot_firmware()` uses a fixed retry loop with narrow error decoding; the frequency estimator mixes frame size, pipe count, and firmware cycle caps, so study it together with platform capability tables and `fw_caps` semantics.
