# Research: sources/bpf-next/drivers/hid/amd-sfh-hid/amd_sfh_pcie.h

Source group: `group-001852-0c83abe64124`
Grouped report: `Docs/researches/groups/group-001852-0c83abe64124_research.md`

## `sources/bpf-next/drivers/hid/amd-sfh-hid/amd_sfh_pcie.h`
Transport-facing register and protocol definitions. It provides MMIO offsets, discovery bit masks, sensor IDs (`HPD_IDX`, `ACS_IDX`, `enum sensor_idx`), packed command/response unions for legacy/v2 firmware, and function declarations shared across PCI/client/descriptor code. Integration role is ABI documentation for the MP2 mailbox protocol. Risk/study point: there are overlapping concepts between legacy enums here and SFH 1.1 enums in `sfh1_1/amd_sfh_interface.h`, so version context matters when reading sensor IDs or response semantics.
