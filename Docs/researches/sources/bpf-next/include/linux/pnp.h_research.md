# Research: sources/bpf-next/include/linux/pnp.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/pnp.h`
Defines Linux Plug and Play core data structures, resource accessors, protocol/driver/card/device types, and registration/resource-management APIs. Key objects are `pnp_dev`, `pnp_card`, `pnp_protocol`, `pnp_driver`, `pnp_card_driver`; inline helpers expose I/O, MEM, IRQ, DMA resources and capability predicates. It depends on the driver model, resources, console suspend policy, and optional protocols (`ISAPNP`, `PNPBIOS`, `PNPACPI`); integration is between firmware-enumerated PnP devices, protocol backends, and driver binding. Risks include using capability macros without considering console suspend restrictions, interpreting resource accessors when `CONFIG_PNP` is off, and the multiple linked-list memberships in device/card objects.
