# Research: sources/bpf-next/drivers/virt/coco/tdx-guest/Kconfig

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/coco/tdx-guest/Kconfig`
- Purpose: config entry for Intel TDX guest driver.
- Important configuration: `TDX_GUEST_DRIVER tristate`, depends on `INTEL_TDX_GUEST`, selects `TSM_REPORTS` and `TSM_MEASUREMENTS`.
- Integration role: combines TDX report generation with measurement-register exposure.
- Study notes: this is the only visible provider here selecting both shared TSM features.
