# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_14_0_0_offset.h

Source group: `group-001505-a830b96f16ac`
Grouped report: `Docs/researches/groups/group-001505-a830b96f16ac_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_14_0_0_offset.h`
- Purpose: offset map for MP revision `14.0.0`, covering only MP1 in the provided chunk.
- Important symbols:
  - Mailbox range is expanded downward: `regMP1_SMN_C2PMSG_0`..`127`, not just `32`..`127`.
  - Interrupt/counter registers moved to `0x0340`..`0x0343`: `IH_CREDIT`, `IH_SW_INT`, `IH_SW_INT_CTRL`, `FPS_CNT`.
  - Scratch bank is dense and complete: `regMP1_SMN_EXT_SCRATCH0`..`31` at `0x03c0`..`0x03df`.
  - All `*_BASE_IDX` values remain `0`.
- Dependencies: this chunk has no paired mask header included, but practical use still depends on external field definitions and SMN register access code.
- Integration role: defines a revised MP1 register layout for newer hardware, especially relevant to mailbox protocol code and scratch/interrupt plumbing.
- Risks:
  - Layout differs materially from `13.x`: new lower mailbox range, relocated interrupt block, and shifted scratch addresses.
  - No MP0 registers or firmware-flags register are present in the provided chunk, so consumers must avoid assuming this header is the full MP register universe.
- Study notes: the most significant architectural cue is that `14.0.0` appears to broaden the mailbox window and reorganize MP1’s local register space, suggesting nontrivial driver branching by IP version.
