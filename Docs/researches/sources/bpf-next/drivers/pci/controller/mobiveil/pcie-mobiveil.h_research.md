# Research: sources/bpf-next/drivers/pci/controller/mobiveil/pcie-mobiveil.h

Source group: `group-002949-998c08b89966`
Grouped report: `Docs/researches/groups/group-002949-998c08b89966_research.md`

## `sources/bpf-next/drivers/pci/controller/mobiveil/pcie-mobiveil.h`
- Purpose: Shared ABI/header for the Mobiveil driver family: register layout, bitfields, constants, data structures, and inline CSR accessors.
- Important symbols: Register families for AXI/PEX address mapping, interrupt status, MSI offsets, LTSSM state, page-selection helpers, window types, and timing constants; structs `mobiveil_pcie`, `mobiveil_root_port`, `mobiveil_msi`, plus optional ops hooks.
- Dependencies: Pulls in Linux PCI/MSI/IRQ types and `../../pci.h` helpers.
- Integration role: Defines the controller contract used by all Mobiveil source files; the inline `mobiveil_csr_read{b,w,l}` / write variants are the standard access path.
- Risks: Many limits are compile-time fixed here (`PCI_NUM_MSI` = 16, `MAX_PIO_WINDOWS` = 8, `IB_WIN_SIZE` = 256 GiB); if hardware variants differ, callers must override behavior via ops or DT counts.
- Study notes: The register macros encode the controller’s windowed register blocks (`PAB_REG_ADDR`, `PAB_EXT_REG_ADDR`), which is important for understanding how per-window programming works.
