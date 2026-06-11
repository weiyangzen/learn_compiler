# Research: sources/bpf-next/drivers/accel/qaic/mhi_controller.c

Source group: `group-001014-f382bbd3799d`
Grouped report: `Docs/researches/groups/group-001014-f382bbd3799d_research.md`

## `sources/bpf-next/drivers/accel/qaic/mhi_controller.c`
- Purpose: QAIC-side MHI controller registration and power/reset sequencing, plus static channel/event configuration for AIC100/AIC200 devices.
- Important symbols: large `aic100_channels[]` / `aic200_channels[]` tables define MHI endpoint names, channel numbers, directions, execution-environment masks, and ring sizes; `mhi_cntrl_configs[]` packages those tables; `qaic_mhi_register_controller()` allocates/configures/registers the controller and powers it up; `mhi_read_reg()` contains a hardware-version register quirk workaround.
- Dependencies: MHI core APIs, PCI device, QAIC reset helper `qaic_dev_reset_clean_local_state()`, firmware image paths by family, and module param `mhi_timeout_ms`.
- Integration role: brings up the transport layer used by higher QAIC modules for control, timesync, SSR, telemetry, logging, and likely data/control messaging.
- Risks: controller behavior is heavily table-driven, so wrong channel definitions are ABI-breaking; special-case `SOC_HW_VERSION` read interception hides bad hardware reads and is essential to link-up logic; async power-up retries only handle a specific `SBL` case.
- Study notes: AIC200 trims the channel set versus AIC100; `shared_msi` changes IRQ flags; runtime PM callbacks are stubs here, so power is managed externally.
