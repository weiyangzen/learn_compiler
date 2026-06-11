# Research: sources/bpf-next/include/dt-bindings/reset/realtek,rtd1295.h

Source group: `group-003738-88ac6408110b`
Grouped report: `Docs/researches/groups/group-003738-88ac6408110b_research.md`

## `sources/bpf-next/include/dt-bindings/reset/realtek,rtd1295.h`
Purpose: RTD1295 reset bindings for multiple soft-reset banks plus ISO reset. Important symbols cover SATA, PCIe, USB, video, display, and peripheral blocks, with many closely related PCIe/SATA PHY lines. Dependencies/integration: consumed with bank-aware controller logic, not as one flat namespace. Risks/study notes: repeated small integers across banks are intentional; PHY/power/stitch/core distinctions are easy to confuse.
