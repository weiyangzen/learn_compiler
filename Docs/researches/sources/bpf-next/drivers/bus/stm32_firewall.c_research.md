# Research: sources/bpf-next/drivers/bus/stm32_firewall.c

Source group: `group-001079-cd48924e997c`
Grouped report: `Docs/researches/groups/group-001079-cd48924e997c_research.md`

## `sources/bpf-next/drivers/bus/stm32_firewall.c`
- Purpose: shared STM32 firewall core. It tracks registered firewall controllers, parses `access-controllers` DT references into `struct stm32_firewall`, exposes grant/release helper APIs, and pre-filters child nodes before platform population.
- Important symbols: controller list and lock, `stm32_firewall_get_firewall()`, `stm32_firewall_grant_access*()`, `stm32_firewall_controller_{register,unregister}()`, and `stm32_firewall_populate_bus()`.
- Dependencies/integration: consumed by controller drivers like ETZPC/RIFSC/debug-bus and by child-device code that wants up-front firewall grants. Parsing relies on `access-controllers`, `#access-controller-cells`, and optional `access-controller-names`.
- Risks/study notes: `stm32_firewall_populate_bus()` mutates the live DT by `of_detach_node(child)` to suppress probing of denied devices; registration lookup matches providers by phandle value; several APIs insist on a non-`U32_MAX` `firewall_id` even when a caller supplies an alternate subsystem ID, which narrows valid use cases.
