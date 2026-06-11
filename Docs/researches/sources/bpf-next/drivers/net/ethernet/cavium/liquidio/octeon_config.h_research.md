# Research: sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_config.h

Source group: `group-002425-84b103087881`
Grouped report: `Docs/researches/groups/group-002425-84b103087881_research.md`

## `sources/bpf-next/drivers/net/ethernet/cavium/liquidio/octeon_config.h`
- Purpose: compile-time hardware/queue configuration header. It defines global limits, CN6xxx/CN23xx default sizes, access macros, and packed configuration structs for IQ/OQ/NIC/misc settings.
- Important symbols: `MAX_OCTEON_*`, `CN23XX_*`/`CN6XXX_*` queue constants, `MAX_IOQS_PER_NICIF`, `struct octeon_iq_config`, `struct octeon_oq_config`, `struct octeon_nic_if_config`, `struct octeon_misc_config`, `struct octeon_config`, `CFG_GET_*` macros.
- Configuration/protocol: encodes default descriptor counts, interrupt moderation thresholds, buffer sizes, per-interface queue counts, and card-type names. Macros such as `MAX_OCTEON_INSTR_QUEUES(oct)` switch behavior by chip family.
- Dependencies: foundational for `octeon_device.c` default config tables and `octeon_droq.c`/IQ setup logic; also shapes link info arrays in `liquidio_common.h`.
- Integration role: acts as the static provisioning layer between chip family selection and runtime queue initialization.
- Risks: many structures use endian-dependent bitfields and are consumed as packed configuration records; changing queue limits or defaults changes memory footprint, interrupt behavior, and descriptor provisioning throughout the driver.
- Study notes: the highest-value parts are the queue-count constants, `CFG_GET_*` accessors, and the per-chip CN23xx versus CN6xxx defaults.
