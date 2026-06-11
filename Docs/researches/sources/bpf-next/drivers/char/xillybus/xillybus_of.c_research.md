# Research: sources/bpf-next/drivers/char/xillybus/xillybus_of.c

Source group: `group-001090-a4c3646ec872`
Grouped report: `Docs/researches/groups/group-001090-a4c3646ec872_research.md`

## `sources/bpf-next/drivers/char/xillybus/xillybus_of.c`
- Purpose: Open Firmware transport wrapper for the shared Xillybus core.
- Important symbols/config: OF matches `xillybus,xillybus-1.00.a` and deprecated `xlnx,xillybus-1.00.a`; `probe` sets up MMIO resource, IRQ, endpoint ownership, then calls `xillybus_endpoint_discovery()`.
- Dependencies/integration: very thin shim over `xillybus_init_endpoint()`, `xillybus_isr()`, and `xillybus_endpoint_remove()`.
- Risks/study notes: there is no transport-specific recovery logic here; failures are effectively all delegated to core discovery or IRQ setup.
