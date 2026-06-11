# Research: sources/bpf-next/drivers/dpll/dpll_netlink.h

Source group: `group-001277-b8bd24544d36`
Grouped report: `Docs/researches/groups/group-001277-b8bd24544d36_research.md`

## `sources/bpf-next/drivers/dpll/dpll_netlink.h`
Purpose: tiny internal header exposing notification entry points used by DPLL core/driver code. Important symbols: `dpll_device_create_ntf()`, `dpll_device_delete_ntf()`, `dpll_pin_create_ntf()`, `dpll_pin_delete_ntf()`. Integration/risk: this is a narrow ABI between core pieces; omission of change-notification declarations here suggests change paths are exported elsewhere, so callers must include the right headers and follow locking contracts from the implementation.
