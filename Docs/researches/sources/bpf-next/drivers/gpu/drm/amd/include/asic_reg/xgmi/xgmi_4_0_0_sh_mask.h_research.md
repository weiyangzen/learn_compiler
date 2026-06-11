# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/xgmi/xgmi_4_0_0_sh_mask.h

Source group: `group-001571-40e1fc0c4933`
Grouped report: `Docs/researches/groups/group-001571-40e1fc0c4933_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/xgmi/xgmi_4_0_0_sh_mask.h`
Purpose: bitfield definition header for XGMI 4.0.0 PCS error status, again exposing shifts and masks for a single register.

Important symbols/configuration:
- All macros target `XGMI0_PCS_GOPX16_PCS_ERROR_STATUS`.
- Bit layout closely matches WAFL 2.4.0.0: error flags for data loss, CRC, BER exceed, parity, replay FIFO faults, deskew, startup/recovery timeouts, and recovery attempts.
- `BERAccumulator` again uses bits `31:24`.

Dependencies:
- Pure macro header with no include dependencies.
- Expected companion is the matching SMN address header.

Integration role:
- Provides the decode table for XGMI link health/status reporting at the register-access layer.

Risks:
- Very similar names across WAFL/XGMI make accidental cross-include or cross-register use plausible.
- Absence of helper macros/functions means callers must know whether a field is single-bit or multi-bit.

Study notes:
- The near-identity with WAFL suggests shared hardware semantics or a reused generator template.
- Differences are mostly namespace/prefix, not field meaning, in this visible subset.
