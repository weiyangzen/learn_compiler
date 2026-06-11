# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/dp.h

Source group: `group-002742-bee3e9afc54f`
Grouped report: `Docs/researches/groups/group-002742-bee3e9afc54f_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/dp.h`
- Purpose: Wi-Fi 7 datapath allocation API header.
- Important symbols/config: declares `ath12k_wifi7_dp_device_alloc()` and `ath12k_wifi7_dp_device_free()`.
- Dependencies: includes `../dp_cmn.h` and Wi-Fi 7 `hw.h`; forward-declares `struct ath12k_base` and `struct ath12k_dp`.
- Integration role: used by `wifi7/core.c` to instantiate the arch-specific datapath object.
- Risks: none in the header itself.
- Study notes: this file intentionally keeps the surface small; the main extensibility point is `dp->ops` setup in `dp.c`.
