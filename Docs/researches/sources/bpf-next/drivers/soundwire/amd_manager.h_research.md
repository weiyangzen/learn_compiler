# Research: sources/bpf-next/drivers/soundwire/amd_manager.h

Source group: `group-003297-9cae8f258f4b`
Grouped report: `Docs/researches/groups/group-003297-9cae8f258f4b_research.md`

## `sources/bpf-next/drivers/soundwire/amd_manager.h`
Purpose: AMD manager hardware definition header containing ACP/SDW register offsets, bit fields, sizing limits, and port-to-register lookup tables. Important symbols: ACP/SDW register macros, command/response masks, power-management bits, max port/DAI counts per ACP revision, `struct sdw_manager_dp_reg`, and static tables `acp63_sdw0_dp_reg`, `acp63_sdw1_dp_reg`, `acp70_sdw_dp_reg`, `sdw_manager_reg_mask_array`. Dependencies: `linux/soundwire/sdw_amd.h` for shared AMD SoundWire types and constants like `AMD_SDW_MAX_MANAGER_COUNT`.

Integration role: central ABI-like contract for `amd_manager.c`; the static tables encode how logical DAI/port numbers map onto concrete MMIO registers. Risks/study notes: this header carries mutable `static` tables rather than `static const`, so they live separately in each translation unit and are theoretically writable; comments document DAI-to-manager-port mapping and are important for DMA-side coordination.
