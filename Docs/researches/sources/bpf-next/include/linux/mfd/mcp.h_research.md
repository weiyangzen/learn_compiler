# Research: sources/bpf-next/include/linux/mfd/mcp.h

Source group: `group-003777-ce305b348a80`
Grouped report: `Docs/researches/groups/group-003777-ce305b348a80_research.md`

## `sources/bpf-next/include/linux/mfd/mcp.h`
- Purpose: interface for an MCP host/controller abstraction with attachable child drivers.
- Important symbols: `struct mcp`, `struct mcp_ops`, wrapper APIs (`mcp_*`), host lifecycle (`mcp_host_alloc/add/del/free`), `struct mcp_driver`, driver register/unregister, and `mcp_priv`.
- Dependencies/integration: includes `linux/device.h`; models a bus-like framework where controller-specific ops are hidden behind function pointers and child drivers bind through `attached_device`.
- Risks: no visible locking contract beyond a spinlock and use count in `struct mcp`; callers must trust implementation for reference-counting and serialization.
- Study notes: `mcp_priv()` indicates `mcp_host_alloc()` overallocates storage for controller-private state, a common kernel pattern worth remembering when tracing implementations.
