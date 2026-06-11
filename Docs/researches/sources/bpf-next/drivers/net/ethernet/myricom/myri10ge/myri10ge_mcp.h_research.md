# Research: sources/bpf-next/drivers/net/ethernet/myricom/myri10ge/myri10ge_mcp.h

Source group: `group-002600-cf3392c24524`
Grouped report: `Docs/researches/groups/group-002600-cf3392c24524_research.md`

## `sources/bpf-next/drivers/net/ethernet/myricom/myri10ge/myri10ge_mcp.h`
- Purpose: Defines the host/firmware ABI for Myri-10G MCP commands, ring descriptors, command statuses, interrupt stats blocks, and feature constants.
- Important symbols/configuration: Firmware version requirement `MXGEFW_VERSION_MAJOR/MINOR`; descriptor structs `mcp_cmd`, `mcp_kreq_ether_send`, `mcp_kreq_ether_recv`, `mcp_irq_data`; command enum `myri10ge_mcp_cmd_type`; send flags (`MXGEFW_FLAGS_*`); RSS/DCA/TSO-related command constants.
- Dependencies: Included directly by `myri10ge.c`.
- Integration role: This header is the real device ABI. `myri10ge.c` is largely a state machine around these command/descriptor definitions.
- Risks: ABI drift would break the driver; many commands have overloaded argument semantics, and several comments describe versioned behavior differences.
- Study notes: For datapath work, focus on `mcp_kreq_ether_send`, `mcp_slot`, and `mcp_irq_data`. For control plane, focus on command enums and comments.
