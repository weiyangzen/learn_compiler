# Research: sources/bpf-next/drivers/edac/ie31200_edac.c

Source group: `group-001281-e17e2251de90`
Grouped report: `Docs/researches/groups/group-001281-e17e2251de90_research.md`

## `sources/bpf-next/drivers/edac/ie31200_edac.c`
- Purpose: Intel E3-1200 family EDAC driver spanning Sandy Bridge through newer client/server host-bridge IDs, with generation-specific MMIO layouts described by `struct res_config`.
- Key symbols: `snb_cfg`, `skl_cfg`, `rpl_s_cfg` define MCHBAR masks, ECC log offsets, DIMM decode fields, and whether CMCI/MCE is used; `ie31200_register_mci()` supports multiple IMCs per one `pci_dev` by creating synthetic `struct device` IDs; `ie31200_get_dimm_config()` decodes MAD DIMM registers into ranks/pages/device width.
- Dependencies/integration: combines PCI config access, MCHBAR MMIO, optional MSR-based ECC log clearing, EDAC MC registration, and MCE decode chain registration for CMCI-capable configs.
- Risks/study notes: `nr_channels` is global rather than per-controller; in the polling path `info.erraddr` is 0 unless an MCE supplied an address, so reported page/offst may be non-informative; DIMMs are marked `EDAC_UNKNOWN` even when controller caps are SECDED; device tables are the ABI boundary here, mapping many PCI IDs directly to register-layout configs.
