# Research: sources/bpf-next/include/soc/microchip/mpfs.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/microchip/mpfs.h`
Defines message/response structs for the PolarFire SoC system controller (`mpfs_mss_msg`, `mpfs_mss_response`) and config-gated APIs for blocking mailbox transactions, controller lookup, flash lookup, and reset-controller registration.

Dependencies include OF, regmap, and implied MTD types. Integration role is cross-subsystem access to the MPFS system controller and mailbox protocol. Risks are conditional API availability and opaque ownership of `struct mpfs_sys_controller`; callers must also supply valid response/data buffers. Study note: message fields like `mbox_offset`/`resp_offset` indicate a shared-memory mailbox layout, not just a command ID protocol.
