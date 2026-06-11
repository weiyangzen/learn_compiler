# Research: sources/bpf-next/include/linux/mmc/sd_uhs2.h

Source group: `group-003787-b120cf0863d3`
Grouped report: `Docs/researches/groups/group-003787-b120cf0863d3_research.md`

## `sources/bpf-next/include/linux/mmc/sd_uhs2.h`
- Purpose: SD UHS-II packet, register, and capability bit definitions for native packet encoding and device-register access.
- Important symbols/config:
  - Packet/header field macros for CCMD/DCMD/RES/DATA/MSG, source/destination/transaction IDs, message categories/codes.
  - Native command argument field definitions, response NACK/error-code bits.
  - I/O address/register map constants (`UHS2_IOADR_*`, `UHS2_DEV_CONFIG_*`, `UHS2_DEV_CMD_*`).
  - Capability/setting field masks for lanes, device addressing, app type, PHY/link versions, FCU count, block length, speed range, dormant/hibernate, preset, interrupts, and clock range.
- Dependencies/integration:
  - Used by `mmc/core.h` UHS-II command container and `mmc/host.h` UHS-II capability/control flows.
- Risks:
  - This is wire/register-level protocol encoding; bit-position mistakes are easy and hard to debug.
  - Several macros have similar names for caps vs settings; callers must distinguish read-only capability registers from programmed setting fields.
- Study notes:
  - Treat as a hardware/protocol register map reference, not as policy logic.
