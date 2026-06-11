# Research: sources/binutils-gdb/sim/bfin/devices.c

Source group: `group-000595-f25bb8eb84f5`
Grouped report: `Docs/researches/groups/group-000595-f25bb8eb84f5_research.md`

## `sources/binutils-gdb/sim/bfin/devices.c`
Purpose: shared helpers for Blackfin device/MMR error handling. It validates MMR alignment/width and converts bad accesses into either MMU faults or hardware-error events.

Important symbols/configuration: `bfin_mmr_invalid`, `dv_bfin_mmr_invalid`, `dv_bfin_mmr_require`, `dv_bfin_mmr_require_16_32`, `dv_get_bus_num`. Core-vs-system MMR split uses `BFIN_CORE_MMR_BASE`.

Dependencies: simulator HW framework (`sim-hw.h`, `hw-device.h`), CEC (`cec_hwerr`), MMU (`mmu_process_fault`), and CPU lookup via `hw_system_cpu`.

Integration role: device models call these helpers before touching MMR state so access-policy behavior stays consistent across peripherals.

Risks: comments admit some prioritization is approximate versus hardware, especially for alignment vs length vs missing-register precedence and system/core distinctions.

Study notes: read this before individual device models; it explains the expected pattern for validating register reads/writes.
