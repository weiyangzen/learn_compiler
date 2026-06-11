# Research: sources/bpf-next/drivers/net/ethernet/sfc/siena/bitfield.h

Source group: `group-002644-fde9f5f5b6d7`
Grouped report: `Docs/researches/groups/group-002644-fde9f5f5b6d7_research.md`

## `sources/bpf-next/drivers/net/ethernet/sfc/siena/bitfield.h`
- Purpose: central bitfield access/manipulation layer for little-endian NIC register/DMA structures up to 128 bits.
- Important symbols: `efx_dword_t`, `efx_qword_t`, `efx_oword_t`; extraction macros `EFX_*_FIELD`, population macros `EFX_POPULATE_*`, mutation macros `EFX_SET_*`, masks `EFX_MASK32/64`.
- Dependencies: relies on kernel endian helpers and `BITS_PER_LONG` to select 32-bit vs 64-bit implementations; intended for MMIO/DMA register definitions elsewhere.
- Integration role: this is binary-tooling-critical infrastructure; register layouts and descriptor packing in the rest of the driver are expressed through these macros rather than native C bitfields.
- Risks: macro-heavy API has shift-width edge cases, architecture-dependent branches, and many variadic wrappers; misuse can silently corrupt on-wire/register encoding.
- Study notes: learn the pattern `FIELD_LBN/WIDTH` -> `EFX_LOW_BIT/HIGH_BIT` -> extract/populate/set. The header avoids C bitfields specifically to preserve layout control and cross-arch efficiency.
