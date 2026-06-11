# Research: sources/bpf-next/drivers/misc/amd-sbi/rmi-core.h

Source group: `group-002300-7114e6023942`
Grouped report: `Docs/researches/groups/group-002300-7114e6023942_research.md`

## `sources/bpf-next/drivers/misc/amd-sbi/rmi-core.h`
Purpose: private shared header for the AMD SB-RMI driver family.
Important symbols: `enum sbrmi_reg` register map, `enum sbrmi_msg_id` mailbox commands, `struct sbrmi_data` state container, and prototypes for mailbox/misc/hwmon helpers.
Dependencies: regmap, miscdevice, mutex, platform headers, and UAPI `amd-apml.h`.
Integration role: common state and constants for bus, protocol, and hwmon layers.
Risks: `rev` is cached in `struct sbrmi_data` and inferred lazily, so callers must respect initialization order.
Study notes: `dev_static_addr` is reused for naming both I2C and I3C instances.
