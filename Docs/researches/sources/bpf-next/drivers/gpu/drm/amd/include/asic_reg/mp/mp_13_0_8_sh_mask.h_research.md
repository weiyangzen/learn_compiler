# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_8_sh_mask.h

Source group: `group-001505-a830b96f16ac`
Grouped report: `Docs/researches/groups/group-001505-a830b96f16ac_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_8_sh_mask.h`
- Purpose: bitfield masks/shifts for the `13.0.8` offset set.
- Important symbols:
  - `MP0/1_SMN_C2PMSG_*__CONTENT_*` are all full-width 32-bit payload definitions.
  - `MP0/1_SMN_IH_CREDIT`, `IH_SW_INT`, and `IH_SW_INT_CTRL` use the same field layout seen in `13.0.6`.
  - MP1-only fields cover `FPS_CNT`, `EXT_SCRATCH0`..`7`, and `MP1_FIRMWARE_FLAGS__INTERRUPTS_ENABLED`.
  - There are no `PUB_CTRL` masks and no `MCMP1_*` machine-check masks in this revision’s visible header.
- Dependencies: companion to `mp_13_0_8_offset.h`; standalone preprocessor data with no code.
- Integration role: lets driver code manipulate mailbox and interrupt-control registers symbolically for the `13.0.8` step.
- Risks:
  - Uniform full-width mailbox masks can obscure that higher-level mailbox protocol semantics are defined elsewhere.
  - Missing mask groups relative to `13.0.6` mean shared helper code must feature-detect by ASIC revision, not by macro-name assumptions.
- Study notes: compared with `13.0.6`, this is a pared-down field catalog focused on messaging, interrupts, a counter, scratch registers, and one firmware flag.
