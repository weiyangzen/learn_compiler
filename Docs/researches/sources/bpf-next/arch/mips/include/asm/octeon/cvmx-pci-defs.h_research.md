# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pci-defs.h

Source group: `group-000779-6e59a1f23710`
Grouped report: `Docs/researches/groups/group-000779-6e59a1f23710_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-pci-defs.h`
- Purpose: raw PCI controller register definitions for Octeon, including config-space mirrors, DMA counters/timers, doorbells, packet-send accounting, MSI reception, interrupt status, BAR1 indexing, and windowed read/write access.
- Important symbols/configuration: `CVMX_PCI_CFG*` macros map standard-ish PCI config registers; `CVMX_PCI_INT_*`, `CVMX_PCI_DMA_*`, `CVMX_PCI_PKTS_SENT*`, `CVMX_PCI_DBELL_X`, and `CVMX_PCI_WIN_*` cover runtime controller behavior. Unions mirror these layouts with many chip-specific variants such as `cn30xx`, `cn31xx`, `cn38xx`, `cn52xxp1`.
- Dependencies: uses fixed-width types, `__BIG_ENDIAN_BITFIELD`, and occasionally `CVMX_ADD_IO_SEG()` for the read-timeout register. Unlike `cvmx-npi-defs.h`, most macros are plain offsets, implying a separate PCI block base in caller code.
- Integration role: this header is the low-level ABI for direct PCI/PCI-X style controller programming. It complements the broader NPI/NPEI headers by isolating the controller-local registers and config-space image.
- Risks: several unions represent slightly different hardware generations under the same register name, so family-specific selection is mandatory. Offsets and config-space fields are close to standard PCI terminology but not interchangeable with generic kernel PCI structs, which can mislead maintainers.
- Study notes: the file naturally splits into config-space image (`cfg00`-`cfg63`), controller status/BIST, DMA/packet counters, interrupts, and window access. `*_ENB2`/`*_SUM2` suggest a second mirrored or receive-side interrupt bank separate from the primary one.
