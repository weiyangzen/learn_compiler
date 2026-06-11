# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/isp_v4_1_1.h

Source group: `group-001349-8b7ef135de66`
Grouped report: `Docs/researches/groups/group-001349-8b7ef135de66_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/isp_v4_1_1.h`
- Purpose: small interface/constant header for ISP 4.1.1 support.
- Important symbols: `MAX_ISP411_MEM_RES`, `MAX_ISP411_INT_SRC`, offset/size constants for PHY0/I2C0/GPIO sensor windows, and `isp_v4_1_1_set_isp_funcs`.
- Dependencies: includes `amdgpu_isp.h` and `ivsrcid/isp/irqsrcs_isp_4_1.h`, so this header bridges generic ISP support with IP-version-specific IRQ source IDs.
- Integration role: defines the resource layout consumed by `isp_v4_1_1.c` when constructing MFD child resources.
- Risks/study notes: no structure definitions here; all behavioral meaning comes from the .c file and referenced shared ISP types.
