# Research: sources/bpf-next/drivers/pci/pcie/rcec.c

Source group: `group-002961-cdb622a6eb5f`
Grouped report: `Docs/researches/groups/group-002961-cdb622a6eb5f_research.md`

## `sources/bpf-next/drivers/pci/pcie/rcec.c`
- RCEC association utility code. It parses the RCEC extended capability, records bitmap/bus-range association data, links matching RCiEP devices back to their RCEC, and offers a walker over associated RCiEPs.
- Key symbols: `pci_rcec_init()/exit()` allocate and free `dev->rcec_ea`; `pcie_link_rcec()` populates `rciep->rcec`; `pcie_walk_rcec()` executes a callback over associated RCiEPs.
- Dependencies/integration: used by port probing and by PME/AER/CXL code that need RCEC-specific traversal instead of subordinate-bus walking.
- Risk/study notes: association logic is split between same-bus bitmap matching and bus-range scans; if `rcec_ea` is absent, all higher-level RCEC flows become no-ops.
