# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_14_0_0_sh_mask.h

Source group: `group-001506-9cf9551ea9ce`
Grouped report: `Docs/researches/groups/group-001506-9cf9551ea9ce_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/mp/mp_14_0_0_sh_mask.h`
- Purpose: auto-generated bitfield metadata for MP 14.0.0 registers, exposing `__SHIFT` and `__MASK` constants for MMIO/SMN register packing and unpacking.
- Important symbols: `MP1_CRU1_MP1_FIRMWARE_FLAGS` defines `INTERRUPTS_ENABLED` and a large `RESERVED` region; `MP1_SMN_C2PMSG_0` through `_127` are all full-width `CONTENT` fields; `MP1_SMN_IH_CREDIT`, `MP1_SMN_IH_SW_INT`, `MP1_SMN_IH_SW_INT_CTRL`, `MP1_SMN_FPS_CNT`, and `MP1_SMN_EXT_SCRATCH0` through `_31` carry the nontrivial field structure.
- Dependencies: meant to be paired with matching offset headers and low-level AMD register access code; by itself it only names bit positions and masks.
- Integration role: defines the ABI-facing register layout for MP1 firmware messaging, interrupt handshakes, FPS counter reads, and scratch register exchange.
- Risks and study notes: almost everything is macro-based and untyped, so version skew against the corresponding offset file would silently misprogram hardware; most `C2PMSG` and scratch registers are plain 32-bit payload slots, so the fields worth studying first are the interrupt/credit registers and `MP1_FIRMWARE_FLAGS`.
