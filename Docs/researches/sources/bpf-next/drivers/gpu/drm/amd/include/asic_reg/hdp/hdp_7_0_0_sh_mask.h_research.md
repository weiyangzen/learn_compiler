# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_7_0_0_sh_mask.h

Source group: `group-001485-9703340910ea`
Grouped report: `Docs/researches/groups/group-001485-9703340910ea_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/hdp/hdp_7_0_0_sh_mask.h`
This is the 7.0.0 bitfield header and the richest visible HDP mask file in the set. It retains the general generated `SHIFT`/`MASK` style but adds new control/override surfaces and some changed error/virtualization encodings.

Important symbols/configuration:
- New MMHUB routing/QoS metadata: `HDP_MMHUB_TLVL`, `HDP_MMHUB_UNITID`.
- Expanded control bits: `HDP_MMHUB_CNTL` now includes `*_OVERRIDE` fields; `HDP_XDP_HDP_MC_CFG` adds host tap request override bits.
- `HDP_MISC_CNTL` includes `EARLY_WRACK_MISSING_PROTECT_ENABLE` and `SYSHUB_CHANNEL_PRIORITY`.
- Error handling is split: `HDP_XDP_MMHUB_ERROR` for status and `HDP_XDP_MMHUB_ERROR_CLR` for clear/writeback semantics.
- Virtualization logging: `HDP_XDP_GPU_IOV_VIOLATION_LOG{,2}` with `VFID_MASK` widened to `0x01F00000L`.

Dependencies/integration:
- Requires the 7.0.0 offset map for register addresses.
- Intended for low-level register programming, error decoding, and virtualization diagnostics.

Risks and study notes:
- `HDP_XDP_MMHUB_ERROR` and `...ERROR_CLR` are not symmetrical: clear bits include FED-related fields that do not appear as status bits in the visible status register. That asymmetry is a likely footgun for generic error handlers.
- The widened `VFID` field in the GPU IOV log is a version-sensitive decoding change.
- Best study points for 7.0.0-specific behavior are `HDP_MMHUB_CNTL`, `HDP_XDP_HDP_MC_CFG`, `HDP_XDP_MMHUB_ERROR_CLR`, and the GPU IOV log registers, since those show the main architectural deltas from 6.0.0.
