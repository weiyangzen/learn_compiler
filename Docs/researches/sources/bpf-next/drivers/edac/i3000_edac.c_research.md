# Research: sources/bpf-next/drivers/edac/i3000_edac.c

Source group: `group-001280-b1d6f6d90999`
Grouped report: `Docs/researches/groups/group-001280-b1d6f6d90999_research.md`

## `sources/bpf-next/drivers/edac/i3000_edac.c`
- Purpose: EDAC driver for Intel 3000/3010 memory hub controllers.
- Important symbols: MMIO/PCI register definitions around `MCHBAR`, `ERRSTS`, `DEAP/EDEAP`; helpers `deap_pfn()`, `deap_offset()`, `deap_channel()`; error capture `i3000_get_error_info()` and reporting `i3000_process_error_info()`; topology discovery `i3000_is_interleaved()` and `i3000_probe1()`.
- Dependencies: PCI config/MMIO access, EDAC MC core, generic PCI parity EDAC via `edac_pci_create_generic_ctl()`.
- Integration role: maps MCHBAR MMIO to derive rank boundaries and channel interleave mode, polls ECC error registers, reports CE/UE with PFN/channel info, and optionally enables generic PCI parity monitoring alongside MC reporting.
- Risks: error register sampling is explicitly racy; the code handles CE-overwritten-by-UE but still may lose detail. Manual fallback initialization in `i3000_init()` duplicates probe logic when normal PCI driver binding did not populate `mci_pdev`.
- Study notes: `edac_op_state` is exposed as a module param here, unlike newer drivers that rely on central core config only.
