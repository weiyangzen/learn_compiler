# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_4xxx/adf_4xxx_hw_data.c

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_4xxx/adf_4xxx_hw_data.c`
4xxx hardware description/population file. It defines firmware object tables (`adf_4xxx_fw_objs`, `adf_402xx_fw_objs`), service-to-firmware layouts (`adf_fw_*_config`), fuse-based AE masking in `get_ae_mask()`, capability synthesis in `get_accel_cap()`, thread enable masks, RL initialization, and `adf_init_hw_data_4xxx()` which fills most function pointers in `struct adf_hw_device_data`. It depends heavily on gen4 shared helpers (`adf_gen4_*`) and on config-service parsing via `adf_get_service_enabled()`. Main integration role is adapting the common QAT core to 401xx/402xx/4xxx SKUs with different firmware names and asym thread masks. Risks/study notes: service mode directly changes capability exposure and firmware object selection; DCC intentionally removes public symmetric capability while retaining chaining support; object count consistency is guarded with `static_assert`.
