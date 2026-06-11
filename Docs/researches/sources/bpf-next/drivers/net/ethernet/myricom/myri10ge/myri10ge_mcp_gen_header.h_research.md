# Research: sources/bpf-next/drivers/net/ethernet/myricom/myri10ge/myri10ge_mcp_gen_header.h

Source group: `group-002600-cf3392c24524`
Grouped report: `Docs/researches/groups/group-002600-cf3392c24524_research.md`

## `sources/bpf-next/drivers/net/ethernet/myricom/myri10ge/myri10ge_mcp_gen_header.h`
- Purpose: Defines the generic firmware header format stored in SRAM or firmware images.
- Important symbols/configuration: `MCP_HEADER_PTR_OFFSET`, MCP type tags (`MCP_TYPE_ETH`, etc.), `struct mcp_gen_header`, and `struct zmcp_info`.
- Dependencies: Used by `myri10ge.c` for firmware validation, version extraction, SRAM sizing, LED pattern support, and adoption of already-running firmware.
- Integration role: Bridges firmware image contents and runtime SRAM-resident firmware metadata.
- Risks: Driver assumes `header_length`/offset fields are trustworthy after basic bounds checks; newer firmware may extend the struct, so code must continue using offset/length validation.
- Study notes: The “fields below this comment are extensions” note explains why the driver checks offsets before touching newer fields like `led_pattern`.
