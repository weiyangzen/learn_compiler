# Research: sources/bpf-next/drivers/net/hyperv/Kconfig

Source group: `group-002681-e624b682b26f`
Grouped report: `Docs/researches/groups/group-002681-e624b682b26f_research.md`

## `sources/bpf-next/drivers/net/hyperv/Kconfig`
- Purpose: Kconfig entry for the Hyper-V synthetic network driver.
- Important symbols/config: `CONFIG_HYPERV_NET` is a tristate gated by `HYPERV_VMBUS`; it selects `UCS2_STRING` and `NLS`.
- Dependencies/integration: this is the build-time enablement switch for the Hyper-V netvsc stack and ties the driver to the VMBus subsystem.
- Risks/study notes: no runtime logic here; the main point is that the driver is unavailable without VMBus support and will build as a module or builtin depending on this symbol.
