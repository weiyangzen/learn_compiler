# Research: sources/bpf-next/include/dt-bindings/mailbox/mediatek,mt8188-gce.h

Source group: `group-003732-b23acd1ddc48`
Grouped report: `Docs/researches/groups/group-003732-b23acd1ddc48_research.md`

## `sources/bpf-next/include/dt-bindings/mailbox/mediatek,mt8188-gce.h`
Purpose: full MT8188 GCE/CMDQ binding catalog. It defines thread priorities, subsystem IDs, a very large event-ID namespace spanning image/camera/display/video/vdec/venc blocks, plus sync tokens/resources for command-queue synchronization. No dependencies in this file. Risks/study notes: this is pure binding ABI with many sparse/reserved ranges, events and sync tokens are separate namespaces even when numbers are close, and manual maintenance burden is high because misnumbering silently breaks firmware-driver handshakes.
