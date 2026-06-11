# Research: sources/bpf-next/drivers/gpu/drm/loongson/lsdc_ttm.h

Source group: `group-001704-54bb1f055232`
Grouped report: `Docs/researches/groups/group-001704-54bb1f055232_research.md`

## `sources/bpf-next/drivers/gpu/drm/loongson/lsdc_ttm.h`
Defines the LSDC TTM-facing ABI: domain bits (`LSDC_GEM_DOMAIN_*`), `struct lsdc_bo`, conversion helpers (`to_lsdc_bo()`, `gem_to_lsdc_bo()`), and the BO/TTM API exported to the rest of the driver. The struct shows what state is locally tracked beyond TTM (`sharing_count`, `kmap`, cached placement array, aligned `size`); study this header first to understand ownership and lifetime expectations in `lsdc_ttm.c`.
