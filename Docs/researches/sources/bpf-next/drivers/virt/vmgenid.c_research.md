# Research: sources/bpf-next/drivers/virt/vmgenid.c

Source group: `group-003508-d576e472e9ef`
Grouped report: `Docs/researches/groups/group-003508-d576e472e9ef_research.md`

## `sources/bpf-next/drivers/virt/vmgenid.c`
- Purpose: platform driver for VM Generation ID exposure via ACPI or DT, feeding clone/fork events into kernel randomness.
- Important symbols: `struct vmgenid_state`, `vmgenid_notify`, `setup_vmgenid_state`, `vmgenid_add_acpi`, `vmgenid_add_of`, `vmgenid_add`, and the ACPI/OF match tables.
- Dependencies: ACPI notification APIs, `devm_memremap` / platform resource mapping, IRQ handling, and randomness helpers `add_device_randomness` / `add_vmfork_randomness`.
- Integration role: watches a hypervisor-provided 16-byte generation ID and injects entropy when it changes, helping cloned VMs diverge their random state.
- Risks: driver stores state in `device->driver_data` directly instead of a typed accessor; no explicit remove path is needed because devm-managed resources dominate, but ACPI notify uninstall is also not visible here.
- Study notes: ACPI path expects an `ADDR` method returning a 2-integer package forming a 64-bit physical address; OF path maps resource 0 and uses IRQ 0 for change notifications.
