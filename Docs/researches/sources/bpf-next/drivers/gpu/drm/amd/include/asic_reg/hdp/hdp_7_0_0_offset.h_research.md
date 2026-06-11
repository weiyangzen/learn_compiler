# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_7_0_0_offset.h

Source group: `group-001485-9703340910ea`
Grouped report: `Docs/researches/groups/group-001485-9703340910ea_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_7_0_0_offset.h`
This is the HDP 7.0.0 offset map, again rooted at base `0x3c80`, but the register layout is not a trivial continuation of 6.0.0. Several registers move, and new control/reporting registers appear.

Important symbols/configuration:
- New early core registers: `regHDP_MMHUB_TLVL` and `regHDP_MMHUB_UNITID` at `0x0008` and `0x0009`.
- Reordered core control window around `regHDP_OUTSTANDING_REQ`, `regHDP_HOST_PATH_CNTL`, `regHDP_CLK_CNTL`, `regHDP_MMHUB_CNTL`, `regHDP_VERSION`.
- `regHDP_XDP_BUSY_STS` and `regHDP_XDP_MMHUB_ERROR` move into the low offset/core area (`0x00d7`, `0x00d8`) instead of remaining only in the later XDP range.
- New reporting/maintenance registers: `regHDP_XDP_MMHUB_ERROR_CLR`, `regHDP_XDP_GPU_IOV_VIOLATION_LOG`, `...LOG2`.

Dependencies/integration:
- Pairs with `hdp_7_0_0_sh_mask.h` for field definitions.
- The offset moves mean any code sharing register tables across versions must branch explicitly.

Risks and study notes:
- This file shows substantive ABI movement, not just additive growth; consumers cannot safely assume 6.0.0-compatible offsets.
- Error reporting is split into status and clear registers in this version.
- GPU IOV logging is first-class here, which is a clue that virtualization/isolation observability became more explicit in this generation.
