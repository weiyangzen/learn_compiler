# Research: sources/bpf-next/net/ncsi/ncsi-pkt.h

Source group: `group-004102-a622fcb2bf0a`
Grouped report: `Docs/researches/groups/group-004102-a622fcb2bf0a_research.md`

## `sources/bpf-next/net/ncsi/ncsi-pkt.h`
- Purpose: on-wire NCSI packet layout definitions and protocol constants for commands, responses, AENs, response codes, and OEM payload framing.
- Important symbols: common headers (`ncsi_pkt_hdr`, `ncsi_cmd_pkt_hdr`, `ncsi_rsp_pkt_hdr`, `ncsi_aen_pkt_hdr`), concrete command/response structs, OEM response wrappers, statistic payload structs, and the `NCSI_PKT_CMD_*` / `NCSI_PKT_RSP_*` / `NCSI_PKT_AEN_*` constant sets.
- Dependencies/config: shared by all command, response, and AEN code; includes ABI-relevant struct layout details like `__packed __aligned(4)` on `ncsi_rsp_gcps_pkt`.
- Integration role: de facto protocol ABI definition for this subsystem; command builders and response validators depend on exact lengths and field placement here.
- Risks: any layout mismatch or incorrect payload constant would break interoperability; variable-length payload structs (`data[]`, `addresses[][ETH_ALEN]`) require extra care from callers when sizing and validating skbs.
- Study notes: this is the best anchor for understanding magic payload sizes used in `ncsi-cmd.c` and `ncsi-rsp.c`.
