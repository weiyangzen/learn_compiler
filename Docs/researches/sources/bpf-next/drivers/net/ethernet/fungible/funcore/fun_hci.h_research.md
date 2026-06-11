# Research: sources/bpf-next/drivers/net/ethernet/fungible/funcore/fun_hci.h

Source group: `group-002458-f3771e826872`
Grouped report: `Docs/researches/groups/group-002458-f3771e826872_research.md`

## `sources/bpf-next/drivers/net/ethernet/fungible/funcore/fun_hci.h`
- Purpose: protocol/ABI header for Fungible host-controller interaction, covering admin commands, data operations, queue creation, port control, RSS, VI/ETH resources, firmware upgrade, kTLS, and Ethernet RX/TX metadata.
- Important symbols/config: request/response common headers with `len8` sizing and big-endian fields; many `*_INIT` macros for correctly packing commands; resource op enums (`FUN_ADMIN_OP_*`), subops, bind types, queue create flags, port capability/attribute enums, RSS/ADI/kTLS structs, and fast-path packet metadata structs (`fun_eth_tx_req`, `fun_eth_cqe`, `fun_eth_offload`).
- Dependencies/integration: consumed by both `funcore` and `funeth`; these structures are written directly into DMA rings/admin queues and therefore define the software/firmware contract.
- Risks/study notes: this is the most ABI-sensitive file in the subset; mistakes in packing, endian conversion, or size calculation will silently corrupt device communication; when studying any Fungible command path, start from the relevant `*_REQ_INIT` macro here.
