# Research: sources/bpf-next/include/linux/soc/ti/ti_sci_protocol.h

Source group: `group-003814-19aee54b28b9`
Grouped report: `Docs/researches/groups/group-003814-19aee54b28b9_research.md`

## `sources/bpf-next/include/linux/soc/ti/ti_sci_protocol.h`
Defines the client-facing TI SCI protocol ABI: a `ti_sci_handle` bundles firmware `version` plus large vtables (`ti_sci_ops`) for SoC reboot, device/clock/power management, resource management, IRQ routing, ring/PSI-L/UDMAP configuration, and processor control. Key data carriers are `ti_sci_resource_desc`, `ti_sci_msg_rm_ring_cfg`, and the UDMAP config structs whose `valid_params` bitmasks gate which register fields firmware should honor. Integration is through `ti_sci_get_handle*()` and optional resource helpers behind `CONFIG_TI_SCI_PROTOCOL`; the `#else` stubs deliberately fail with `-EINVAL`/`ERR_PTR`. Main risks are ABI drift and caller misuse: many comments stress that usage counts must be balanced by clients, there is no internal refcounting for device/clock acquisition, and the valid-bit protocol means partially initialized config structs can silently misprogram firmware-visible state.
