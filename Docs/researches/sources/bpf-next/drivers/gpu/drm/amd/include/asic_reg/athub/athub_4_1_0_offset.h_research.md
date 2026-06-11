# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/athub/athub_4_1_0_offset.h

Source group: `group-001459-bffea8952dd0`
Grouped report: `Docs/researches/groups/group-001459-bffea8952dd0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/athub/athub_4_1_0_offset.h`
Purpose: register-offset map for ATHUB 4.1.0. It plays the same role as the 3.0.0 offset header but reflects a newer register layout.

Important symbols/configuration:
- XPB block still starts at `0x3000` and keeps the main router/P2P register families.
- Visible XPB additions/changes versus 3.0.0:
  - `regXPB_CLG_EXTRA0` and `regXPB_CLG_EXTRA1` replace the single `CLG_EXTRA` naming pattern.
  - new validity registers such as `regXPB_CLG_GFX_MATCH_VLD` and `regXPB_CLG_MM_MATCH_VLD`.
  - new mapping tables `regXPB_CLG_GFX_UNITID_MAPPING0..7` and `regXPB_CLG_MM_UNITID_MAPPING0..3`.
  - ordering of some existing status/control registers differs, e.g. `regXPB_WCB_STS` now sits at `0x0048`.
- RPB block base changes to `0x31d0`.
- Visible RPB additions/changes:
  - new `regATHUB_SHARED_VIRT_RESET_REQ`.
  - reordered placement of `ATHUB_MISC_CNTL`, `ATHUB_MEM_POWER_LS`, and perf-counter registers.
  - performance block is denser and starts later (`0x0092` onward for `regRPB_PERFCOUNTER0_CFG` etc.).

Dependencies/integration role:
- Same dependency model as other offset headers: pure macro metadata consumed by ASIC-version-specific driver code.
- Must be matched with the correct 4.1.0 field definitions; using 3.0.0 masks or assumptions would be unsafe.

Risks:
- Cross-version confusion is especially likely because many register names are preserved while offsets and register set composition change.
- New CLG/mapping registers imply expanded functionality; older code that assumes the 3.0.0 register inventory may silently misprogram 4.1.0 hardware.
- Absence of field definitions in this prompt means offset-only analysis cannot confirm bit layout for the new registers.

Study notes:
- This file is useful for tracking IP evolution: routing/P2P concepts remain stable, while CLG/matching and virtualization/reset support appear to have expanded.
- The strongest concrete takeaway is not semantics but layout drift: any ATHUB programming path must branch by IP version, not just by register name.
