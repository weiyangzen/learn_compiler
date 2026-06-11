# Research: sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_cmd.h

Source group: `group-002466-8243ecbb5601`
Grouped report: `Docs/researches/groups/group-002466-8243ecbb5601_research.md`

## `sources/bpf-next/drivers/net/ethernet/hisilicon/hns3/hns3pf/hclge_cmd.h`
- Purpose: command-queue ABI header for PF-side HNS3 hardware/firmware interaction. It defines command payload layouts, bitfields, register offsets, and `hclge_cmd_send()` entrypoint used by the rest of the driver.
- Important symbols: `hclge_cmd_setup_basic_desc()` wraps common descriptor init; `HCLGE_TQP_*`, `HCLGE_CFG_*`, `HCLGE_MAC_*`, VLAN/PFC/FD/TSO/GRO/reset/FEC/SFP constants define wire-format bit positions; many `struct ..._cmd` types map 24-byte command payloads exactly.
- ABI sensitivity: pervasive `__le16/__le32/__le64`, packed layout (`#pragma pack(1)` for `hclge_mac_ethertype_idx_rd_cmd`), fixed-size reserved fields, and descriptor-chaining expectations make this header binary-interface critical.
- Dependencies: Linux endian/types/MMIO headers, `hnae3.h`, and `hclge_comm_cmd.h`; consumers in DCB, debugfs, error handling, TM, VLAN, MAC, FD, and reset flows cast `desc.data` to these structs.
- Integration role: this is the shared schema layer tying higher-level policy code to firmware opcodes and device registers; most PF control paths depend on these definitions to encode/decode commands correctly.
- Risks: bitfield misuse, wrong descriptor count for multi-BD commands, packed struct alignment assumptions, and silent firmware/driver drift if layouts change without synchronized opcode support.
- Study notes: group the file mentally by subsystem: queue/interrupt setup, buffer/TM/DCB, MAC/link/FEC, VLAN/filtering, queue control/reset, loopback/LED, flow director, diagnostics, device specs, PHY/WoL.
