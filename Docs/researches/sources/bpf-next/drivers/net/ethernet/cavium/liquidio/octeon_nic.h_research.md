# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_nic.h

Source group: `group-002426-c39d5d394b2f`
Grouped report: `Docs/researches/groups/group-002426-c39d5d394b2f_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_nic.h`
- Purpose: declares NIC control/data packet wrapper structs and inline command builders for 64-byte PCI instructions.
- Important symbols: `struct octnic_ctrl_pkt` and `struct octnic_data_pkt` are the high-level submission containers; `union octnic_cmd_setup` encodes gather/checksum/timestamp flags and payload sizing; `octnet_prepare_pci_cmd_o2()` and `_o3()` fill chip-specific instruction headers.
- Format/config: CN6xxx uses `ih2`/O2 format, later CN23xx uses `ih3` + `pki_ih3`/O3 format. Both encode `OPCODE_NIC` and `OPCODE_NIC_NW_DATA`, ordered tags, per-port QoS, gather count or data size, and checksum/timestamp flags in IRH OSSP.
- Dependencies/integration: consumes queue metadata from `oct->instr_queue[setup->s.iq_no]->txpciq`; called by higher-level TX path before `octnet_send_nic_data_pkt()`.
- Risks: these builders reach into queue configuration at send time, so invalid `iq_no` or stale queue state will build malformed hardware commands. The inline full-queue check reserves two entries, matching IQ posting logic.
- Study notes: compare O2 vs O3 builders to understand device-generation differences in PKI header handling and queue/port tagging.
