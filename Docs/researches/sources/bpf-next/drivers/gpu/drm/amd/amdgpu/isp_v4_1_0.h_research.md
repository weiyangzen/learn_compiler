# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/isp_v4_1_0.h

Source group: `group-001348-820ca7352b9f`
Grouped report: `Docs/researches/groups/group-001348-820ca7352b9f_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/isp_v4_1_0.h`
- Purpose: ISP 4.1.0 public definitions for resource counts, MMIO offsets/sizes, interrupt source header inclusion, and function registration.
- Important symbols/config: `MAX_ISP410_MEM_RES`, `MAX_ISP410_SENSOR_RES`, `MAX_ISP410_INT_SRC`; offsets/sizes for PHY0, I2C0, and GPIO sensor windows; `isp_v4_1_0_set_isp_funcs`.
- Dependencies/integration: includes `amdgpu_isp.h` and ISP IRQ source definitions from `ivsrcid/isp/irqsrcs_isp_4_1.h`; used by the C file and callers wiring ISP support.
- Risks/study notes: constants here directly shape resource construction in `isp_v4_1_0.c`; mismatches with hardware layout would mis-register child devices.
