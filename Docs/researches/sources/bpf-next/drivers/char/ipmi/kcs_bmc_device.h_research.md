# Research: sources/bpf-next/drivers/char/ipmi/kcs_bmc_device.h

Source group: `group-001086-67a273889ad8`
Grouped report: `Docs/researches/groups/group-001086-67a273889ad8_research.md`

## `sources/bpf-next/drivers/char/ipmi/kcs_bmc_device.h`
- Purpose: hardware-backend API for KCS BMC devices.
- Important symbols: `struct kcs_bmc_device_ops` with IRQ-mask management and byte I/O hooks; declarations for `kcs_bmc_handle_event()`, `kcs_bmc_add_device()`, `kcs_bmc_remove_device()`.
- Integration role: hardware drivers implement this vtable and then register `struct kcs_bmc_device` with the core.
- Study notes: this is the backend-facing half of the KCS BMC split; paired with `kcs_bmc_client.h`.
