# Research: sources/bpf-next/drivers/pci/pcie/tlp.c

Source group: `group-002961-cdb622a6eb5f`
Grouped report: `Docs/researches/groups/group-002961-cdb622a6eb5f_research.md`

## `sources/bpf-next/drivers/pci/pcie/tlp.c`
- Shared TLP log helper library for AER and DPC. It computes effective log length, reads header/prefix log DWs from config space, and formats them for printk.
- Key symbols: `aer_tlp_log_len()`, `dpc_tlp_log_len()`, `pcie_read_tlp_log()`, and `pcie_print_tlp_log()`.
- Dependencies/integration: AER (`aer.c`) and DPC (`dpc.c`) call into this file after deciding whether a TLP header should be considered valid; it uses `struct pcie_tlp_log` from common PCIe headers.
- Risk/study notes: non-Flit mode currently hard-codes `header_len = 4` after reading, so detailed interpretation beyond standard header DWs is intentionally deferred.
