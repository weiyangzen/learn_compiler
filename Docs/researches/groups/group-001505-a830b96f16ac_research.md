## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_6_offset.h`
- Purpose: generated register-offset map for AMD MP/SMU IP revision `13.0.6`. It names SMN-addressable registers as preprocessor macros, split by address block.
- Important symbols:
  - `regMP0_SMN_C2PMSG_32`..`103` and `regMP1_SMN_C2PMSG_32`..`127`: mailbox/message registers.
  - `regMP0/1_SMN_IH_CREDIT`, `IH_SW_INT`, `IH_SW_INT_CTRL`: interrupt-handler credit/software-interrupt registers.
  - MP1-only extras: `regMP1_SMN_FPS_CNT`, `regMP1_SMN_PUB_CTRL`, `regMP1_SMN_EXT_SCRATCH0`..`31` with `EXT_SCRATCH9` notably absent.
  - `regMP1_FIRMWARE_FLAGS` in a separate public/CRU block at `0xbee00a`.
  - Every register also gets a `*_BASE_IDX`, all `0` in this file.
- Dependencies: pure macro header; practical use depends on code elsewhere that performs MMIO/SMN access and on the matching `mp_13_0_6_sh_mask.h` for field extraction.
- Integration role: this is the address side of the MP programming ABI for this ASIC step. Driver code can stay symbolic instead of hardcoding numeric offsets.
- Risks:
  - Strong revision coupling: offsets must match exactly with MP `13.0.6`; reusing with another stepping is unsafe.
  - MP0 and MP1 are not symmetric; consumers must not assume identical mailbox/scratch coverage.
  - Sparse scratch numbering can cause off-by-one mistakes during loops or table generation.
- Study notes: the file is clearly auto-generated from register specs; most value lies in the layout differences between MP0 vs MP1 and in the high, out-of-band `FIRMWARE_FLAGS` address.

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

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_13_0_8_offset.h`
- Purpose: offset header for MP/SMU revision `13.0.8`, same style as `13.0.6` but with a smaller visible register set.
- Important symbols:
  - MP0 mailbox block: `regMP0_SMN_C2PMSG_32`..`103` plus `IH_CREDIT`, `IH_SW_INT`, `IH_SW_INT_CTRL`.
  - MP1 mailbox block: `regMP1_SMN_C2PMSG_32`..`127`, `IH_*`, `FPS_CNT`, and only `EXT_SCRATCH0`..`7`.
  - `regMP1_FIRMWARE_FLAGS` exists in a public block, but at `0xbee009` rather than the `13.0.6` value.
  - `regMP1_SMN_PUB_CTRL` and the larger scratch-bank range from `13.0.6` are not present in this chunk.
- Dependencies: meant to be used with `mp_13_0_8_sh_mask.h` and whatever MP access helpers the DRM AMD codebase provides.
- Integration role: version-specific ABI constants for code targeting the `13.0.8` MP hardware layout.
- Risks:
  - Similar names across `13.0.6` and `13.0.8` hide real differences: firmware-flags address changed, visible scratch range shrank, and `PUB_CTRL` is absent.
  - Consumers must not infer contiguous feature support from older revision headers.
- Study notes: this file is best read as an evolutionary variant of `13.0.6`; the main research value is in what disappeared or moved.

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
