# Research: sources/bpf-next/drivers/edac/pnd2_edac.c

Source group: `group-001282-56f1614507de`
Grouped report: `Docs/researches/groups/group-001282-56f1614507de_research.md`

## `sources/bpf-next/drivers/edac/pnd2_edac.c`
- Purpose: Intel Pondicherry2 EDAC driver for Apollo Lake and Denverton. It is primarily an address-decoder plus MCE consumer: it turns system addresses from machine checks into channel/DIMM/rank/bank/row/column reports.
- Important symbols/config:
  - `struct dunit_ops` abstracts per-platform register access, ECC checks, DIMM discovery, region construction, and PMI-to-memory translation. `apl_ops` and `dnv_ops` are selected by CPU ID.
  - Global region/interleave state (`mot`, `as0/as1/as2`, `top_lm/top_hm`, selectors, hash masks) is built once by `get_registers()`.
  - Register access differs sharply by platform: APL uses hidden P2SB mailbox reads (`apl_rd_reg()`), DNV uses PCI/MMIO (`dnv_rd_reg()`).
  - First-stage decode: `sys2pmi()` removes MMIO gaps, applies symmetric/asymmetric/MOT interleave rules, and chooses PMI address/index.
  - Second-stage decode: `apl_pmi2mem()` uses `dimms[]` geometry tables plus optional bank/rank hashing; `dnv_pmi2mem()` reconstructs row/bank/column from hardware mapping registers.
  - Error path: `pnd2_mce_check_error()` filters MCEs, `pnd2_mce_output_error()` decodes address and reports through `edac_mc_handle_error()`.
  - Debug path (`CONFIG_EDAC_DEBUG`): write an address to debugfs to exercise decode logic without a real MCE.
- Dependencies: x86 CPU matching, P2SB sideband access, PCI/MMIO register reads, MCE notifier chain, EDAC MC core, debugfs, and `pnd2_edac.h` bitfield structs.
- Integration role: one EDAC memory controller registered only when GHES/hypervisor ownership checks allow it; it consumes machine-check events rather than polling the controller.
- Risks:
  - Heavy use of file-global mutable decode state (`ops`, region structs, masks, `pnd2_mci`) means the design assumes a single controller instance.
  - Address decode is complex and fragile; small mistakes in register interpretation or hash-bit removal can misidentify DIMMs.
  - APL mailbox code temporarily unhides the P2SB device; failures around busy/status handling are hardware-sensitive.
- Study notes: read it in layers: platform register fetch, region construction, `sys2pmi()`, per-platform `pmi2mem()`, then MCE integration.
