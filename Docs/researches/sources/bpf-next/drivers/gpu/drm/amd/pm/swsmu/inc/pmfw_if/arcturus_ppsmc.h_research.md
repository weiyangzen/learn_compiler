# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/arcturus_ppsmc.h

Source group: `group-001598-d582487c5543`
Grouped report: `Docs/researches/groups/group-001598-d582487c5543_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/swsmu/inc/pmfw_if/arcturus_ppsmc.h`
- Arcturus PMFW command ABI header defining response codes and the ASIC-specific `PPSMC_MSG_*` mailbox numbers for feature control, BACO, table transfer, DPM, VCN power gating, reset, BTC, XGMI, and OOB functions.
- Important symbols include `SetAllowedFeaturesMaskLow/High`, `Enable/DisableSmuFeatures*`, `EnterBaco`/`ExitBaco`, `PowerUpVcn*`/`PowerDownVcn*`, `PrepareMp1ForUnload`, `SoftReset`, `SetXgmiMode`, `DFCstateControl`, and `LightSBR` with its explicit parameter semantics in the comment.
- Dependencies are again just the backend implementation layer that speaks the mailbox protocol; the generic layer never uses these macros directly, but backend `ppt_funcs` implementations must align with them.
- Integration role is narrower than `amdgpu_smu.h`: this file defines the hard numeric interface that underpins generic operations like feature-mask programming, VCN gating, BACO transitions, reset handling, and XGMI power management for Arcturus.
- Risks are ABI drift and semantic mismatch: message IDs are per-ASIC, and comments show behaviorful commands (`LightSBR`) where the integer payload matters as much as the opcode.
