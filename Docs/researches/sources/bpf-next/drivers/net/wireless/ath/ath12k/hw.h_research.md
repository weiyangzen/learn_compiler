# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/hw.h

Source group: `group-002740-33113f192490`
Grouped report: `Docs/researches/groups/group-002740-33113f192490_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/hw.h`
- Purpose: ath12k hardware/platform parameter model plus firmware/board constants and a small amount of board-data metadata typing.
- Important symbols:
  - target limits/macros: vdev/station counts, decap mode constants, file names, queue defaults;
  - `struct ath12k_hw_params`: the main per-chip capability/config table, including firmware layout, ring topology, monitor support, REO LUT support, `rxdma1_enable`, `iova_mask`, MLO/link defaults, and function tables;
  - `struct ath12k_hw_ops`: chip hooks for pdev/mac/ring selection and frame-link behavior;
  - firmware board-data types: `ath12k_fw_ie`, `ath12k_bd_ie_*`, `ath12k_bd_ie_type_str()`.
- Dependencies: `linux/mhi.h`, `linux/uuid.h`, `wmi.h`, `hal.h`.
- Integration role: global hardware capability/config source used across boot, HAL, RX/TX datapath, firmware loading, and monitor/ring setup.
- Risks:
  - booleans in `hw_params` drive major control-flow forks throughout the datapath (`rxdma1_enable`, `reoq_lut_support`, `dp_primary_link_only`, `supports_monitor`);
  - file-name and firmware-layout constants are part of deployment ABI with userspace firmware packaging.
- Study notes: when reading ath12k code, treat `hw_params` as the primary feature switchboard; many “why does this branch exist?” questions resolve there.
