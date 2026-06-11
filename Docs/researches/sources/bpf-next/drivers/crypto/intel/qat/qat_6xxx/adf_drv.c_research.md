# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_6xxx/adf_drv.c

Source group: `group-001240-41cdf75641ea`
Grouped report: `Docs/researches/groups/group-001240-41cdf75641ea_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_6xxx/adf_drv.c`
Modernized gen6 PF probe driver using devm teardown actions. `adf_probe()` reads all relevant fuses up front, enables PCI before devmgr registration cleanup hooks are installed, initializes gen6 hw data, creates config (`adf_gen6_cfg_dev_init()` chooses `sym`, `dc`, or `sym;asym` based on SKU/id), maps fixed BAR numbers via `pcim_iomap_region()`, saves PCI state for FLR recovery, then brings the device up. Dependencies include gen6 shared constants, heartbeat config preservation, common config/debugfs/devmgr, and hw-data callbacks. Compared with older PF drivers, integration is tighter with devm lifetime management and fixed BAR-to-slot remapping (`bar_map[]`). Risks: no `.remove` callback means teardown relies on managed actions and PCI core behavior; the AE validity check uses `ADF_GEN6_ACCELERATORS_MASK`, which is slightly non-obvious because it tests admin AE presence indirectly.
