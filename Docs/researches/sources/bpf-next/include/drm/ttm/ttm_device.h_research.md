# Research: sources/bpf-next/include/drm/ttm/ttm_device.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/drm/ttm/ttm_device.h`
Top-level TTM device/global state header: global BO accounting (`ttm_glob`), the driver callback table `ttm_device_funcs`, and per-device state (`ttm_device`) with managers, page pool, LRU lock, address-space mapping, and delayed-delete workqueue. It depends on TTM resource/pool headers and integrates as the entry point for bringing TTM into a driver; risks center on callback completeness/correctness and on global/per-device state coupling through manager arrays and shared shrink/swap infrastructure.
