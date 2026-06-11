# Research: sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-csr.h

Source group: `group-002808-583f02a2503c`
Grouped report: `Docs/researches/groups/group-002808-583f02a2503c_research.md`

## `sources/bpf-next/drivers/net/wireless/intel/iwlwifi/iwl-csr.h`
- Large register-definition header for CSR/HBUS/SHR access, interrupt bits, reset/power-control flags, EEPROM/OTP access, MSIX causes, HW revision decoding, and MAC-address CSR locations. It documents access rules: CSR via plain PCI read/write, HBUS via NIC-access-grab, SHR through indirect PCIEX control/data.
- Integration role is low-level register ABI for transport and debug code. Risks/study points: comments encode important operational constraints, not just naming; newer families repurpose init/reset flags (`BZ` path), and many derived macros such as `CSR_HW_RFID_TYPE()` or `CSR_ADDR_BASE(trans)` are central to firmware-name generation and hardware matching.
