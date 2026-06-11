# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_0_offset.h

Source group: `group-001528-545f8b204993`
Grouped report: `Docs/researches/groups/group-001528-545f8b204993_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/sdma0/sdma0_4_0_offset.h`
Purpose: MMIO register map for SDMA0 4.0. Each `mmSDMA0_*` macro is a register offset within the `sdma0_sdma0dec` block, with `*_BASE_IDX` metadata alongside it.

Important symbols/configuration: base comment says block base address `0x4980`. The map is grouped by function: microcode and VM registers at low offsets, global control/status around `0x001a`..`0x0061`, then queue/context windows: `GFX_*` at `0x0080+`, `PAGE_*` at `0x00e0+`, `RLC0_*` at `0x0140+`, and `RLC1_*` at `0x01a0+`. This regular spacing is useful for spotting per-context register families.

Dependencies: intended to be used with register access helpers and with the corresponding `*_default.h` and `*_sh_mask.h` files. The numeric offsets have no meaning without the field definitions from the mask header.

Integration role: provides the ABI-like contract between driver code and hardware register layout. Any code that reads/writes SDMA0 registers will need these symbolic offsets instead of hardcoded literals.

Risks: version-specific layout matters. Mixing 4.0 offsets with a different SDMA revision would hit wrong registers. `BASE_IDX` is always `0` here, so any code assuming multiple base windows from this header alone would be wrong. The presence of `PAGE_*` in 4.0 is a material compatibility detail.

Study notes: use this file to answer “where is the register?” The repeating `RB_*`, `IB_*`, `DOORBELL*`, `CSA_ADDR*`, and `MIDCMD_*` groups reveal the queue model of the engine.
