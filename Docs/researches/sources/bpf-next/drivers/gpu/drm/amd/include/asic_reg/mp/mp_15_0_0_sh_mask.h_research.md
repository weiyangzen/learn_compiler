# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_15_0_0_sh_mask.h

Source group: `group-001506-9cf9551ea9ce`
Grouped report: `Docs/researches/groups/group-001506-9cf9551ea9ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_15_0_0_sh_mask.h`
- Purpose: field-mask definitions for MP 15.0.0 register contents, used to decode or construct values written to MP1 and MPASP communication/control registers.
- Important symbols: MPASP message masks cover only `C2PMSG_60` through `_79`, `100` through `_103`, and `109`, plus `IH_CREDIT`, `IH_SW_INT`, and `IH_SW_INT_CTRL`; MP1 still exposes full-width `C2PMSG_0` through `_127`, `IH_*`, `FPS_CNT`, `EXT_SCRATCH0` through `_31`; firmware flags keep the same `INTERRUPTS_ENABLED` and `RESERVED` split.
- Dependencies: designed to accompany `mp_15_0_0_offset.h`; the macros assume external code handles register IO and bitfield composition.
- Integration role: provides the field ABI for newer SMU/ASP mailbox traffic and status/control exchange on 15.0.0 parts.
- Risks: the header does not include masks for the PCRU ASP registers introduced in the offset file, so users either treat those as raw 32-bit payloads or depend on masks from elsewhere; that asymmetry is worth verifying before touching those paths.
- Study notes: compared with 14.0.2, this version looks more minimal on the ASP side and drops the visible `MP1_SMN_PUB_CTRL` bitfield, so the safest reading is that 15.0.0 shifts some control semantics out of the previously exposed SMN layout.
