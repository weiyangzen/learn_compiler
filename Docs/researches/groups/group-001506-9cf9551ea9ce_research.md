## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_14_0_0_sh_mask.h`
- Purpose: auto-generated bitfield metadata for MP 14.0.0 registers, exposing `__SHIFT` and `__MASK` constants for MMIO/SMN register packing and unpacking.
- Important symbols: `MP1_CRU1_MP1_FIRMWARE_FLAGS` defines `INTERRUPTS_ENABLED` and a large `RESERVED` region; `MP1_SMN_C2PMSG_0` through `_127` are all full-width `CONTENT` fields; `MP1_SMN_IH_CREDIT`, `MP1_SMN_IH_SW_INT`, `MP1_SMN_IH_SW_INT_CTRL`, `MP1_SMN_FPS_CNT`, and `MP1_SMN_EXT_SCRATCH0` through `_31` carry the nontrivial field structure.
- Dependencies: meant to be paired with matching offset headers and low-level AMD register access code; by itself it only names bit positions and masks.
- Integration role: defines the ABI-facing register layout for MP1 firmware messaging, interrupt handshakes, FPS counter reads, and scratch register exchange.
- Risks and study notes: almost everything is macro-based and untyped, so version skew against the corresponding offset file would silently misprogram hardware; most `C2PMSG` and scratch registers are plain 32-bit payload slots, so the fields worth studying first are the interrupt/credit registers and `MP1_FIRMWARE_FLAGS`.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_14_0_2_offset.h`
- Purpose: auto-generated register address map for MP 14.0.2, assigning symbolic `reg...` offsets plus `BASE_IDX` selectors for several address blocks.
- Important symbols/configuration: full `regMP1_SMN_C2PMSG_0` through `_127` range at SMN base index `1`; `regMP1_SMN_IH_CREDIT`, `regMP1_SMN_IH_SW_INT`, `regMP1_SMN_IH_SW_INT_CTRL`, `regMP1_SMN_FPS_CNT`, `regMP1_SMN_PUB_CTRL`, and `regMP1_SMN_EXT_SCRATCH0` through `_31`; MPASP has a smaller visible message subset at base index `0`; `regMP1_CRU1_MP1_FIRMWARE_FLAGS` sits in MMIO public space with base index `7`.
- Dependencies: consumed with the matching `_sh_mask.h` header and the driver’s register read/write helpers; comments expose address-block boundaries and base addresses but no access logic.
- Integration role: this is the coordinate system the driver uses to reach SMU MP1, MPASP, and public firmware-flag registers on 14.0.2 parts.
- Risks: correctness is entirely version-sensitive; mixing these offsets with another generation’s masks or base-index tables would target the wrong hardware path. A visible anomaly is `regMPASP_SMN_C2PMSG_119_BASE_IDX` appearing without a matching `regMPASP_SMN_C2PMSG_119` define in the provided text.
- Study notes: the main deltas from 14.0.0-visible material are the added `PUB_CTRL` register and the explicit MPASP block, which suggests a split control plane between MP1 and ASP firmware endpoints.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_14_0_2_sh_mask.h`
- Purpose: bitfield companion to the 14.0.2 offset map, describing how to interpret values stored in MP1, MPASP, and public firmware-flag registers.
- Important symbols: MP1 still exposes `C2PMSG_0` through `_127` as 32-bit `CONTENT`; `MP1_SMN_PUB_CTRL__LX3_RESET` is the notable new control bit; MPASP has mask entries for a limited message subset plus `IH_CREDIT`, `IH_SW_INT`, and `IH_SW_INT_CTRL`; `MP1_CRU1_MP1_FIRMWARE_FLAGS` matches the interrupt-enable layout.
- Dependencies: intended to be used with `mp_14_0_2_offset.h`; driver code will combine register offsets from one header with field masks from this one.
- Integration role: encodes the field-level ABI for SMU message mailboxes, interrupt credit/ack flow, ASP-side message access, and MP1 firmware-state inspection.
- Risks: sparse MPASP coverage means call sites must know exactly which ASP messages exist for this ASIC version; any mismatch between offset and mask generation would be hard to detect at compile time.
- Study notes: compared with 14.0.0, the interesting additions are the ASP register family and `PUB_CTRL/LX3_RESET`; compared with the offset file, the visible MPASP coverage remains selective rather than contiguous.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_15_0_0_offset.h`
- Purpose: register offset table for MP 15.0.0, covering SMN message windows, scratch registers, interrupt plumbing, public firmware flags, and an additional ASP public PCRU block.
- Important symbols/configuration: MP1 SMN remains broad (`C2PMSG_0` through `_127`, `IH_*`, `FPS_CNT`, `EXT_SCRATCH0` through `_31`) at base index `1`; MPASP SMN is reduced to selected message IDs plus `IH_*` at base index `0`; new `regMPASP_PCRU1_MPASP_C2PMSG_64` through `_71` live in `mp_SmuMpASPPub_PcruDec` at base address `0x3800000`, base index `3`; `regMP1_CRU1_MP1_FIRMWARE_FLAGS` now uses base index `5`.
- Dependencies: pairs with the 15.0.0 mask header and the driver’s register access layer; comments document separate address spaces rather than behavior.
- Integration role: this file expresses the hardware routing changes for 15.0.0, especially the split between ASP SMN space and ASP public PCRU space.
- Risks: the base-index change for firmware flags (`7` in 14.0.2 visible data, `5` here) is the kind of generation-specific detail that would break accesses if abstracted poorly; similarly, ASP registers now span multiple blocks and could be confused.
- Study notes: key deltas versus 14.0.2 are the disappearance of visible `MP1_SMN_PUB_CTRL`, the tighter ASP SMN subset, and the addition of PCRU-based ASP message registers, which likely reflects an interface relocation on newer ASICs.

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_15_0_0_sh_mask.h`
- Purpose: field-mask definitions for MP 15.0.0 register contents, used to decode or construct values written to MP1 and MPASP communication/control registers.
- Important symbols: MPASP message masks cover only `C2PMSG_60` through `_79`, `100` through `_103`, and `109`, plus `IH_CREDIT`, `IH_SW_INT`, and `IH_SW_INT_CTRL`; MP1 still exposes full-width `C2PMSG_0` through `_127`, `IH_*`, `FPS_CNT`, `EXT_SCRATCH0` through `_31`; firmware flags keep the same `INTERRUPTS_ENABLED` and `RESERVED` split.
- Dependencies: designed to accompany `mp_15_0_0_offset.h`; the macros assume external code handles register IO and bitfield composition.
- Integration role: provides the field ABI for newer SMU/ASP mailbox traffic and status/control exchange on 15.0.0 parts.
- Risks: the header does not include masks for the PCRU ASP registers introduced in the offset file, so users either treat those as raw 32-bit payloads or depend on masks from elsewhere; that asymmetry is worth verifying before touching those paths.
- Study notes: compared with 14.0.2, this version looks more minimal on the ASP side and drops the visible `MP1_SMN_PUB_CTRL` bitfield, so the safest reading is that 15.0.0 shifts some control semantics out of the previously exposed SMN layout.
