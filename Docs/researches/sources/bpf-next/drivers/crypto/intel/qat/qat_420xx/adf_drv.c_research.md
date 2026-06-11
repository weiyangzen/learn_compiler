# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_420xx/adf_drv.c

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_420xx/adf_drv.c`
PCI PF driver entrypoint for QAT 420xx. `adf_probe()` allocates `adf_accel_dev`/`adf_hw_device_data`, reads revision and `ADF_GEN4_FUSECTL4_OFFSET`, derives AE/accelerator masks, initializes config via `adf_gen4_cfg_dev_init()`, maps BARs selected by `ADF_GEN4_BAR_MASK`, enables DMA, then calls `adf_dev_up()` and `adf_sysfs_init()`. Cleanup is centralized in `adf_cleanup_accel()` and used from probe failure, remove, and shutdown. Dependencies are the common device manager/config/debugfs/gen4 helpers plus the 420xx-specific `adf_init_hw_data_420xx()`/`adf_clean_hw_data_420xx()`. Risk points: probe rejects devices if AE bit 0 is absent (`~ae_mask & 0x01`), assumes gen4 BAR layout, and `adf_shutdown()` does not null-check the lookup result.
