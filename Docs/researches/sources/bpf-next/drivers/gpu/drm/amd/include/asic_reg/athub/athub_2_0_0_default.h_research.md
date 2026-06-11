# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/athub/athub_2_0_0_default.h

Source group: `group-001454-0776db69b331`
Grouped report: `Docs/researches/groups/group-001454-0776db69b331_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/athub/athub_2_0_0_default.h`

- Purpose: reset/default-value table for ATHUB 2.0.0 MMIO registers. Every macro is a register default literal named `mm..._DEFAULT`, grouped by `athub_atsdec`, `athub_xpbdec`, and `athub_rpbdec`.
- Important symbols/configuration:
  - ATS defaults include `mmATC_ATS_CNTL_DEFAULT`, fault controls/status defaults, VMID/PASID mapping defaults, perf counter defaults, PCIe ATS/PASID/PRI defaults, `mmATC_ATS_SDPPORT_CNTL_DEFAULT`, and virtualization state.
  - XPB defaults cover router maps, CLG matching/masks, P2P BAR config (`mmXPB_P2P_BAR_CFG_DEFAULT` is `0x0000000f`), interface config (`mmXPB_INTF_CFG_DEFAULT` is `0x000f1040`), clock gating, and unit-ID mapping tables.
  - RPB defaults define arbitration, tag counts, switching, ATS control (`mmRPB_ATS_CNTL_DEFAULT` is `0x58088422`), perf counter reset state, and SDP/NBIF port controls.
- Dependencies: intended to pair with the corresponding register-address and shift/mask headers for ATHUB 2.0.0. Driver init or validation code can compare live register state against these constants or use them as baseline programming values.
- Integration role: this file captures hardware bring-up assumptions for one ASIC revision. It is effectively static configuration data that informs initialization, reset sequencing, suspend/resume restoration, and debug dumps.
- Risks:
  - Defaults are revision-locked; mixing this file with `1_x_x` masks or addresses would produce subtle misconfiguration.
  - A zero default often means “disabled/uninitialized,” but that semantic is not encoded here; consumers must not overinterpret raw literals.
  - Some resources expanded relative to the 1.8.0 mask file view, e.g. more VF/VMID-related defaults are present, so cross-version code must not assume identical register sets.
- Study notes: the most useful reading pattern is to line up these defaults with the matching field masks from the same ASIC generation and decode the notable nonzero values. The densest policy defaults are in `ATS_CNTL`, `ATHUB_MISC_CNTL`, `XPB_INTF_CFG`, `XPB_CLK_GAT`, `RPB_*_CNTL`, and the CLG/unit-ID mapping tables.
