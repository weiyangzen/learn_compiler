# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_6_0_0_offset.h

Source group: `group-001485-9703340910ea`
Grouped report: `Docs/researches/groups/group-001485-9703340910ea_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_6_0_0_offset.h`
This header is the register offset map for HDP 6.0.0 at base address `0x3c80`. Each register gets a `reg...` offset plus a `..._BASE_IDX` macro; all visible `BASE_IDX` values are `0`, so the file models a single register aperture rather than multiple indexed banks.

Important symbols/configuration:
- Core HDP programming window: `regHDP_NONSURFACE_*`, `regHDP_SURFACE_*`, `regHDP_HOST_PATH_CNTL`, `regHDP_MISC_CNTL`, `regHDP_MEM_POWER_CTRL`, `regHDP_MMHUB_CNTL`, `regHDP_VERSION`, `regHDP_CLK_CNTL`.
- MEMIO debug/programming path: `regHDP_MEMIO_*` at `0x00f6`-`0x00fa`.
- Large XDP direct-to-HDP window: `regHDP_XDP_DIRECT2HDP_FIRST` through `...LAST`, then P2P mailbox/BAR/config/status registers.
- Error reporting endpoint: `regHDP_XDP_MMHUB_ERROR` at `0x014a`.

Dependencies/integration:
- This file supplies address offsets only; field semantics live in the matching `hdp_6_0_0_sh_mask.h`.
- It is intended to back MMIO access code that adds these offsets to the block base.

Risks and study notes:
- The dense reserved region `regHDP_XDP_D2H_RSVD_3` through `...34` suggests auto-generated hardware space; consumers should not infer behavior from naming alone.
- This version lacks some registers visible in later/earlier variants, notably `HDP_MMHUB_TLVL`, `HDP_MMHUB_UNITID`, error-clear, and GPU IOV violation log registers.
- Offsets are not stable across versions; even familiar registers need exact-version lookup.
