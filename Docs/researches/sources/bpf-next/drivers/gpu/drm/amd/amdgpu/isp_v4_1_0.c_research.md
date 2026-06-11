# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/isp_v4_1_0.c

Source group: `group-001348-820ca7352b9f`
Grouped report: `Docs/researches/groups/group-001348-820ca7352b9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/isp_v4_1_0.c`
- Purpose: ISP 4.1.0 integration layer that exposes the ISP block as MFD hotplug child devices with memory/IRQ resources and shared platform data.
- Important symbols/config: `isp_4_1_0_int_srcid[]` maps 8 ISP interrupt source IDs; `isp_v4_1_0_hw_init` allocates `mfd_cell`, `resource`, and `isp_platform_data`; child names are `"amd_isp_capture"`, `"amd_isp_i2c_designware"`, and `"amdisp-pinctrl"`; `isp_v4_1_0_hw_fini` tears them down.
- Dependencies/integration: depends on `amdgpu_isp`, `mfd_add_hotplug_devices`, `amdgpu_irq_create_mapping`, and MMIO base/size from `amdgpu_device`. This is a bridge from amdgpu device discovery into subdevices rather than ISP processing logic itself.
- Risks: multiple dynamic allocations with shared failure cleanup make ownership important; `rmmio_size` sanity check is minimal; all IRQ resource names are identical (`"isp_4_1_0_irq"`), which is legal but not very diagnostic.
- Study notes: the file is mainly resource plumbing. Follow the resource arrays and offsets to understand how capture, I2C, and GPIO/pinctrl are split into separate child devices.
