# Research: sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_common.h

Source group: `group-002483-4dcf9f3d49f1`
Grouped report: `Docs/researches/groups/group-002483-4dcf9f3d49f1_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_common.h`
- Purpose: header for fm10k generic hardware helpers and raw register access macros.
- Important symbols: `FM10K_REMOVED`, `fm10k_write_reg`, `fm10k_write_sw_reg`, `fm10k_write_flush`, plus prototypes for generic bus/invariant/queue/stats/host-state helpers.
- Dependencies: `fm10k_type.h` for hardware structs and register constants; Linux MMIO helpers such as `writel`; `READ_ONCE` and `unlikely`.
- Integration role: standardizes safe MMIO access patterns across the fm10k driver, especially around hot-unplug or device-removal cases where `hw_addr`/`sw_addr` may be null.
- Risks: accessors silently no-op when the mapped address is gone; that is correct for teardown safety but can mask higher-level logic errors if callers assume writes always hit hardware.
- Study notes: this file is small but central; its MMIO macros explain the removal-aware behavior seen across `fm10k_common.c` and `fm10k_ethtool.c`.
