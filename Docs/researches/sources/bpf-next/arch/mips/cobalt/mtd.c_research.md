# Research: sources/bpf-next/arch/mips/cobalt/mtd.c

Source group: `group-000770-5b784afb3a04`
Grouped report: `Docs/researches/groups/group-000770-5b784afb3a04_research.md`

## `sources/bpf-next/arch/mips/cobalt/mtd.c`
- Purpose: publishes the onboard flash as a `physmap-flash` platform device with one fixed `firmware` partition.
- Important symbols: `cobalt_mtd_partitions`, `cobalt_flash_data`, resource `0x1fc00000-0x1fc7ffff`, init `cobalt_mtd_init`.
- Dependencies/config: MTD physmap platform binding.
- Integration role: hard-wires a single flash geometry/partition layout into the platform.
- Risks: no probe error handling; partitioning is static and tiny by modern standards.
- Study notes: unlike Octeon’s dynamic flash probing, Cobalt uses a fixed platform-device declaration.
