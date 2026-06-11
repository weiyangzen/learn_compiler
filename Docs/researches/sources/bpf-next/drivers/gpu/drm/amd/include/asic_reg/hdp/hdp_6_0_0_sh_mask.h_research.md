# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_6_0_0_sh_mask.h

Source group: `group-001485-9703340910ea`
Grouped report: `Docs/researches/groups/group-001485-9703340910ea_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_6_0_0_sh_mask.h`
This is the 6.0.0 companion bitfield header. Like the 5.2.1 file, it is pure macro metadata: `__SHIFT` and `MASK` definitions for the registers named in the 6.0.0 offset table.

Important symbols/configuration:
- Core address/flag control: `HDP_NONSURFACE_*`, `HDP_SURFACE_*`, `HDP_NONSURF_*`.
- Host/memory control: `HDP_HOST_PATH_CNTL`, `HDP_MISC_CNTL`, `HDP_MEM_POWER_CTRL`, `HDP_CLK_CNTL`, `HDP_MMHUB_CNTL`.
- Debug/low-level IO: `HDP_SW_SEMAPHORE`, `HDP_DEBUG0`, `HDP_MEMIO_*`.
- XDP and P2P flow control: `HDP_XDP_D2H_FLUSH`, `HDP_XDP_P2P_*`, `HDP_XDP_HDP_MBX_MC_CFG`, `HDP_XDP_HDP_MC_CFG`, `HDP_XDP_HST_CFG`.
- Error/status surfaces: `HDP_XDP_BUSY_STS`, `HDP_XDP_STICKY`, `HDP_XDP_MMHUB_ERROR`.

Dependencies/integration:
- Depends on the matching 6.0.0 offset header for actual register locations.
- Designed for compile-time field composition; there is no runtime logic here.

Risks and study notes:
- Compared with 5.2.1/7.0.0, this version exposes a smaller control surface: no `HDP_MMHUB_TLVL`, no `HDP_MMHUB_UNITID`, no GPU IOV violation log fields, and no explicit error-clear register.
- `HDP_MISC_CNTL` is a useful version-diff marker: it lacks some bits visible in other generations, so reused programming sequences can silently drift.
- `HDP_XDP_MMHUB_ERROR` includes FED/NACK/RESP state bits; any decoder must stay aligned to this exact layout.
