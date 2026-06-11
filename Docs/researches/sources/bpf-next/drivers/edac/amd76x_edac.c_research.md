# Research: sources/bpf-next/drivers/edac/amd76x_edac.c

Source group: `group-001278-0dc5896f3241`
Grouped report: `Docs/researches/groups/group-001278-0dc5896f3241_research.md`

## `sources/bpf-next/drivers/edac/amd76x_edac.c`
- Purpose: legacy PCI EDAC driver for AMD 761/762 memory controllers using polling of controller status registers.
- Important symbols: `AMD76X_ECC_MODE_STATUS`, `AMD76X_DRAM_MODE_STATUS`, and `AMD76X_MEM_BASE_ADDR` define the small MMIO/PCI config interface. `amd76x_get_error_info()` fetches and clears CE/UE status; `amd76x_init_csrows()` derives csrow geometry from base/mask registers.
- Dependencies: plain PCI driver model, EDAC MC core, and optional generic EDAC PCI control object. No OF/ACPI/SMN/MSR complexity is present here.
- Integration role: `amd76x_probe1()` allocates a 2-layer EDAC MC (`8` chip-select rows, `1` channel), maps hardware ECC mode to EDAC capability, installs polling via `mci->edac_check`, and registers a matching PCI control node.
- Risks: row/page attribution is simplistic and legacy-specific; error handling reports the first page of the row rather than a precise fault address. The file assumes a single controller instance for the PCI control object. There is no interrupt path, so detection latency depends on EDAC polling mode.
- Study notes: this is a compact reference for an older EDAC style: direct PCI config polling, minimal abstraction, and straightforward csrow population from controller masks.
