# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/wafl/wafl2_4_0_0_smn.h

Source group: `group-001571-40e1fc0c4933`
Grouped report: `Docs/researches/groups/group-001571-40e1fc0c4933_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/wafl/wafl2_4_0_0_smn.h`
Purpose: SMN address definition for the WAFL PCS error-status register.

Important symbols/configuration:
- `smnPCS_GOPX1_0_PCS_GOPX1_PCS_ERROR_STATUS` is defined as `0x11cf0210`.

Dependencies:
- No includes or types.
- Intended companion to the matching `wafl2_4_0_0_sh_mask.h` bitfield header.

Integration role:
- Supplies the physical/logical register address that low-level SMN access code would read before decoding with the mask header.

Risks:
- Single literal address with no abstraction or documentation in-file.
- Any ASIC mismatch would silently direct reads to the wrong register block.

Study notes:
- The file is minimal by design: address-only headers separate register location from field layout.
- Comparing with XGMI headers is useful to see whether only base addresses changed or fields changed too.
