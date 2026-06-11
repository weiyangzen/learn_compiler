# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-npi-defs.h

Source group: `group-000779-6e59a1f23710`
Grouped report: `Docs/researches/groups/group-000779-6e59a1f23710_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-npi-defs.h`
- Purpose: register definitions for the older NPI block, including input/output queues, DMA doorbells and counters, PCI config-space mirrors, interrupt status, memory-access windows, and per-port instruction/pair rings.
- Important symbols/configuration: top-level `CVMX_NPI_*` macros provide full MMIO addresses via `CVMX_ADD_IO_SEG()`. Core unions include `cvmx_npi_ctl_status`, `cvmx_npi_dma_control`, `cvmx_npi_input_control`, `cvmx_npi_output_control`, `cvmx_npi_int_enb`/`int_sum`, and the `cvmx_npi_pci_cfg*`/`cvmx_npi_pci_*` register family.
- Dependencies: requires `CVMX_ADD_IO_SEG()` and external Octeon family handling in surrounding headers; uses `__BIG_ENDIAN_BITFIELD` plus fixed-width integers. Some definitions expose chip-specific layouts for `cn30xx`, `cn31xx`, `cn38xxp2`, `cn50xx`.
- Integration role: bridges the packet/DMA side of NPI with the embedded PCI controller register model. It is the source of symbolic register names for queue setup, DMA submission, interrupt enablement, and direct PCI config manipulation in board support or driver code.
- Risks: the same logical register has multiple silicon-specific layouts, so family mismatches can silently corrupt hardware setup. There is also mixed scope here: pure NPI control, PCI control, and port queue state live in one file, which increases the chance of confusing transport-layer concepts.
- Study notes: a useful reading split is: queue/buffer setup (`BASE_ADDR_*`, `SIZE_*`, `NUM_DESC_*`), DMA (`LOWP/HIGHP_*`), interrupt planes (`INT_ENB`/`INT_SUM`), then PCI config/status (`PCI_CFG*`, `PCI_CTL_STATUS_2`, `PCI_INT_*`). The per-family union variants show the evolutionary path from 1-port to 4-port hardware.
