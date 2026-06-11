# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_accel_engine.c

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_accel_engine.c`
Acceleration-engine firmware lifecycle manager. `adf_ae_init()` allocates loader state and initializes/reset HAL, `adf_ae_fw_load()` requests MMP/UOF blobs and either loads a monolithic object or iterates firmware objects through `uof_get_*` callbacks, `adf_ae_start()`/`adf_ae_stop()` drive HAL start/stop, and shutdown/release tear down firmware and HAL state. Dependencies are firmware loader/HAL interfaces plus hw-data firmware naming/object-selection callbacks. Integration role: converts `adf_hw_device_data` firmware metadata into actual AE microcode loading. Risks: firmware-object loading hard-fails on null object names or AE masks; cleanup paths call both `adf_ae_fw_release()` and `qat_hal_deinit()`, so ownership distinctions matter.
