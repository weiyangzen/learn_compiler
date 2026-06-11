# Research: sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_i2c.c

Source group: `group-001644-c20453cb184c`
Grouped report: `Docs/researches/groups/group-001644-c20453cb184c_research.md`

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_i2c.c`
- Purpose: software DDC/I2C implementation over Hibmc GPIO registers for the VGA DAC path.
- Important symbols/config: open-drain behavior is emulated by toggling GPIO direction; `hibmc_ddc_create()` installs `i2c-algo-bit` callbacks with 20 µs bit delay and 2 ms timeout.
- Dependencies: DRM device parentage, PCI/MMIO access through `hibmc_drm_private`, Linux `i2c-algo-bit`.
- Integration role: provides the adapter consumed by `hibmc_drm_vdac.c` for EDID probing.
- Risks/study notes: GPIO register offsets are hard-coded locally, not in the main register header; signal sampling mutates direction registers, which may have side effects if shared.
