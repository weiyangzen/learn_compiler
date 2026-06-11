# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-npei-defs.h

Source group: `group-000779-6e59a1f23710`
Grouped report: `Docs/researches/groups/group-000779-6e59a1f23710_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-npei-defs.h`
- Purpose: large MMIO register map for the Octeon NPEI block, covering BAR/window programming, DMA engines, packet input/output paths, MSI routing, interrupt status/masks, debug state, and BIST/state registers.
- Important symbols/configuration: `CVMX_NPEI_*` macros define raw register offsets, often indexed by `offset` with masked ranges; unions like `cvmx_npei_dma_control`, `cvmx_npei_ctl_status`, `cvmx_npei_int_*`, `cvmx_npei_pkt*`, and `cvmx_npei_msi_*` expose register bitfields. Many unions include chip-specific views such as `cn52xx`, `cn52xxp1`, `cn56xxp1`.
- Dependencies: relies on fixed-width integer types and `__BIG_ENDIAN_BITFIELD` for layout selection. Unlike `cvmx-npi-defs.h`, these macros are mostly raw offsets rather than `CVMX_ADD_IO_SEG()` addresses, so another layer must provide the NPEI base.
- Integration role: this is a hardware/ABI contract header for low-level Octeon PCIe/NPEI drivers. It lets driver code read/write registers with symbolic names while preserving SoC revision differences inside the union definitions.
- Risks: correctness depends on exact compiler bitfield layout and endianness selection; chip-family-specific overlays reuse the same register addresses with different semantics, so using the wrong union variant is a real bug source. The file is also easy to misuse because many macros are only offsets, not full addresses.
- Study notes: the file is organized by functional clusters: BAR/window access, DMA, interrupts/MSI, packet input/output, then generic state/debug. The repeated `*_p1` and `cn*` union members are the key signal that register interpretation changes by silicon revision.
