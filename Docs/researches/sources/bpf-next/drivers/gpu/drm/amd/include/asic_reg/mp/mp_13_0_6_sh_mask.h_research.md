# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_6_sh_mask.h

Source group: `group-001505-a830b96f16ac`
Grouped report: `Docs/researches/groups/group-001505-a830b96f16ac_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_6_sh_mask.h`
- Purpose: companion bitfield-definition header for MP `13.0.6`; it gives `SHIFT` and `MASK` macros for decoding/encoding registers named in the offset header.
- Important symbols:
  - `MP0/1_SMN_C2PMSG_*__CONTENT_MASK` and `MP1_SMN_EXT_SCRATCH*__DATA_MASK` are full-width `0xFFFFFFFFL`, so these registers are treated as opaque 32-bit payload slots.
  - `MP0/1_SMN_IH_CREDIT` splits into `CREDIT_VALUE` and `CLIENT_ID`.
  - `MP0/1_SMN_IH_SW_INT` splits into `ID` and `VALID`; `IH_SW_INT_CTRL` exposes `INT_MASK` and `INT_ACK`.
  - MP1-specific control fields: `MP1_SMN_FPS_CNT__COUNT`, `MP1_SMN_PUB_CTRL__LX3_RESET`, `MP1_FIRMWARE_FLAGS__INTERRUPTS_ENABLED`.
  - Extra 64-bit machine-check style definitions appear at the end: `MCMP1_IPIDT0`, `MCMP1_STATUST0`, `MCMP1_MISC0T0`.
- Dependencies: intended to be paired with `mp_13_0_6_offset.h`; consumers need integer types wide enough for the 64-bit `MCMP1_*` masks.
- Integration role: provides the semantic layer over raw offsets so low-level driver code can set/read individual fields without open-coded bit math.
- Risks:
  - `MCMP1_*` masks exist here without matching offsets in the provided chunk, so users need to source those addresses elsewhere.
  - Literal suffixes are mixed around 32-bit and 64-bit masks; careless typing/casting in consumers can truncate values.
  - Many registers are modeled as opaque 32-bit words, so protocol meaning is external to this file.
- Study notes: the only nontrivial field structure here is around interrupt control, firmware flags, pub reset, and the appended MCA-related registers; everything else is payload plumbing.
