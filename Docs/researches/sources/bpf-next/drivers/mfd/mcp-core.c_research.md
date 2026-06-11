# Research: sources/bpf-next/drivers/mfd/mcp-core.c

Source group: `group-002292-d906b1130339`
Grouped report: `Docs/researches/groups/group-002292-d906b1130339_research.md`

## `sources/bpf-next/drivers/mfd/mcp-core.c`
- Generic Multimedia Communications Port framework: registers the `mcp` bus, exposes locking wrappers around controller ops (`mcp_enable/disable`, divisor setters, register read/write), and provides host/device lifecycle helpers (`mcp_host_alloc/add/del/free`, `mcp_driver_register/unregister`).
- Integration role is infrastructure rather than a specific PMIC; child codec/telecom drivers bind to the synthetic `mcp` bus through the embedded `attached_device`. Risks/study notes: `mcp_bus_match()` always returns 1, device naming is fixed to `"mcp0"`, and correctness depends on callers balancing `mcp_enable()`/`mcp_disable()`.
