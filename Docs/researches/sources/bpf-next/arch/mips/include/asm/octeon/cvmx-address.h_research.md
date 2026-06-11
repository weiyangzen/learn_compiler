# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-address.h

Source group: `group-000776-f21a814196cb`
Grouped report: `Docs/researches/groups/group-000776-f21a814196cb_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-address.h`
Purpose: Octeon address-format definitions for virtual, physical, IO, scratchpad, and DMA window addressing.

Important symbols/configuration:
- Enums classify XKSEG subspaces and add-window decodes: `cvmx_mips_xkseg_space_t`, `cvmx_add_win_dec_t`, `cvmx_add_win_dma_dec_t`.
- `union cvmx_addr_t` overlays many address interpretations: generic VA, XKPHYS, physical memory/IO, scratchpad, DMA window, DID-space.
- Macros such as `CVMX_ADD_SEG`, `CVMX_ADD_IO_SEG`, `CVMX_ADDR_DIDSPACE`, `CVMX_ADDR_DID`, `CVMX_FULL_DID` construct addresses.
- DID constants enumerate many on-chip units (`CVMX_OCT_DID_*`).

Dependencies:
- Pure type/macro header; it depends on standard fixed-width integer types being available via surrounding includes.

Integration role:
- Shared vocabulary for Octeon MMIO and physical-address construction; other Octeon register headers use `CVMX_ADD_IO_SEG()` heavily.

Risks:
- Bitfield layout differs by `__BIG_ENDIAN_BITFIELD`; code inspecting union members must use the correct build endianness.
- Comments note Octeon-I ignores some upper bits; software portability across Octeon families requires care.

Study notes:
- This is foundational for all `cvmx-*defs.h` headers.
- The union is best read as a hardware decode reference, not a normal in-memory data structure.
