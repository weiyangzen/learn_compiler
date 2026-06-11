# Research: sources/bpf-next/arch/arm/plat-orion/include/plat/addr-map.h

Source group: `group-000717-3980041ce5a4`
Grouped report: `Docs/researches/groups/group-000717-3980041ce5a4_research.md`

## `sources/bpf-next/arch/arm/plat-orion/include/plat/addr-map.h`
Purpose: declarations for Orion CPU/MBUS address window programming.

Important symbols/configuration: `struct orion_addr_map_cfg` describes SoC window layout, remap capability, base MMIO, hardware IO coherency, and optional per-window callbacks; `struct orion_addr_map_info` describes one mapping tuple (`win/base/size/target/attr/remap`); init helpers `orion_config_wins`, `orion_setup_cpu_win`, `orion_setup_cpu_mbus_target`.

Dependencies: `struct mbus_dram_target_info` from MBUS code and MMIO access in the implementation not shown here.

Integration role: provides the contract used by platform PCIe/bridge/window setup code to program decode windows consistently across Orion variants.

Risks: fields are `const int`/`const u32` inside structs, so these objects are meant to be statically initialized and not mutated; callers must supply correct window geometry because there is no visible validation here.

Study notes: this header is the abstraction layer between generic Orion window logic and SoC-specific bridge register layouts.
