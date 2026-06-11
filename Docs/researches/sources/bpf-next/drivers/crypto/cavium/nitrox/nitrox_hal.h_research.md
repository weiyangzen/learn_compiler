# Research: sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_hal.h

Source group: `group-001228-0114c0dcc0a2`
Grouped report: `Docs/researches/groups/group-001228-0114c0dcc0a2_research.md`

## `sources/bpf-next/drivers/crypto/cavium/nitrox/nitrox_hal.h`
- Purpose: public interface for HAL/configuration routines.
- Important symbols/config: prototypes for all `nitrox_config_*`, ring enable, LBC invalidation, mode switch, HW info, and mailbox interrupt helpers.
- Integration/study notes: use this as the map of HAL entry points; implementation detail lives entirely in `nitrox_hal.c`.
