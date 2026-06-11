## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`

This chunk is a generated register-field definition header for AMD DCN 3.0.0 display hardware. It exposes `__SHIFT` and `_MASK` macros for MMIO register bitfields, so driver code can pack/unpack hardware values without hardcoding literals. The visible portion centers on display writeback OGAM data, MPCC composition blocks, and MPCC-attached OGAM/gamut-remap programming.

Important symbols and configuration visible here:
- `DWB_OGAM_RAMB_*`: writeback OGAM RAM-B region programming for per-channel (`_B`, `_G`, `_R`) start/end/base/slope/offset fields.
- `DWB_OGAM_RAMB_REGION_0_1` through `_32_33`: packed definitions for LUT region layout, each register holding two regions’ `LUT_OFFSET` and `NUM_SEGMENTS`.
- `MPCC0_...` through `MPCC5_...`: repeated field layouts for six MPCC instances, including source selection (`TOP_SEL`, `BOT_SEL`, `OPP_ID`), blend behavior (`MPCC_CONTROL`), stereo/surface-mixing control (`MPCC_SM_CONTROL`), update locking, gain/background color, memory power, and idle/busy status.
- `MPCC_OGAM0_...` through `MPCC_OGAM3_...`: per-OGAM-instance LUT control, dual RAM banks (`RAMA` and `RAMB`), region layout, and gamut-remap coefficient/mode registers.
- Gamut remap coefficient registers such as `MPC_GAMUT_REMAP_C11_C12_A` encode two 16-bit coefficients per register, repeated for matrix rows/variants `A` and `B`.

Dependencies and integration role:
- This file depends only on the C preprocessor in the visible chunk, but semantically it depends on matching register-address headers and driver helpers elsewhere that apply these masks/shifts to actual MMIO reads/writes.
- The naming scheme ties directly to hardware blocks (`DWB`, `MPCC`, `OGAM`, `MPC`), so display pipeline code can configure composition, output gamma, LUT segmentation, and gamut remapping using symbolic fields rather than raw bit math.
- These macros are hardware-interface definitions: they form part of the driver-to-ASIC contract and are effectively ABI-like for register programming.

Risks:
- The file is heavily repetitive across instances and color channels; copy/paste or generation mistakes would be hard to spot manually and could silently program the wrong field.
- Many fields are tightly packed, for example paired region descriptors and dual 16-bit coefficient registers; incorrect masking/shifting would corrupt adjacent values.
- Banked LUT programming (`RAMA` vs `RAMB`) and per-instance replication (`MPCC0`..`5`, `OGAM0`..`3`) increase the chance of using the wrong macro family in call sites.
- Because this is partial and generated-looking, edits here would be high-risk unless the generator/source-of-truth is also understood.

Study notes:
- Treat the header as a register map, not logic-bearing code.
- The visible structure suggests three main concerns: LUT segmentation for OGAM, MPCC blending/composition control, and 3x4 gamut-remap matrix loading.
- When tracing behavior in driver code, look for helpers that combine `*_MASK` and `__SHIFT` with register names from matching offset headers; those call sites will reveal how these fields are actually programmed.
