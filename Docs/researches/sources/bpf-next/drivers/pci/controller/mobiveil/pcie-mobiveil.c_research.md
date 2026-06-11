# Research: sources/bpf-next/drivers/pci/controller/mobiveil/pcie-mobiveil.c

Source group: `group-002949-998c08b89966`
Grouped report: `Docs/researches/groups/group-002949-998c08b89966_research.md`

## `sources/bpf-next/drivers/pci/controller/mobiveil/pcie-mobiveil.c`
- Purpose: Low-level Mobiveil controller helpers for paged CSR access, generic register read/write, inbound/outbound window programming, and link polling.
- Important symbols: `mobiveil_pcie_sel_page()` and `mobiveil_pcie_comp_addr()` implement the controller’s paged register addressing scheme above `0xc00`; `program_ib_windows()` / `program_ob_windows()` write translation-window registers and increment configured-window counters; `mobiveil_bringup_link()` polls LTSSM.
- Dependencies: Uses macros/constants from `pcie-mobiveil.h`, Linux MMIO helpers, and optional platform ops (`pcie->ops->link_up`).
- Integration role: Shared utility layer under the Mobiveil host logic; all CSR accesses in other Mobiveil files funnel through these helpers.
- Risks: Page selection is global mutable controller state, so any unsynchronized concurrent CSR access to paged registers would be hazardous; window-size programming uses `~(size - 1)` and assumes power-of-two/aligned sizes from callers.
- Study notes: The page-selection mechanism is the key hardware quirk. When tracing a register access, determine whether the offset is direct (`< PAGED_ADDR_BNDRY`) or remapped through `PAGE_SEL`.
