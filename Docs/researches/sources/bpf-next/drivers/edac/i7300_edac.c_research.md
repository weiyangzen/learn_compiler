# Research: sources/bpf-next/drivers/edac/i7300_edac.c

Source group: `group-001281-e17e2251de90`
Grouped report: `Docs/researches/groups/group-001281-e17e2251de90_research.md`

## `sources/bpf-next/drivers/edac/i7300_edac.c`
- Purpose: EDAC PCI driver for Intel 7300/Clarksboro FBDIMM memory controllers; enumerates branch/channel/slot topology and reports global/FBD ECC events.
- Key symbols: `struct i7300_pvt` caches PCI functions 16.{0,1,2} and 21/22.0 plus `mtr`, `mir`, `ambpresent`; `decode_mtr()` derives DIMM size/type/EDAC mode from MTR bitfields; error paths use `FERR_GLOBAL_*`, `FERR_FAT_FBD`, `FERR_NF_FBD`, `RECMEM*`, `NRECMEM*`.
- Dependencies/integration: depends on PCI config-space access and EDAC core APIs (`edac_mc_alloc`, `edac_get_dimm`, `edac_mc_handle_error`, `edac_pci_create_generic_ctl`); registers a `pci_driver`, uses polling via `mci->edac_check`.
- Risks/study notes: corrected-error reporting passes `branch >> 1`, which collapses both branches to 0; `AMBASE` is read into the low 32 bits of a `u64`; DIMM presence is inferred from `MTR` only because `AMBPRESENT` mapping is unclear; topology is sensitive to single-channel vs mirrored/lockstep modes.
