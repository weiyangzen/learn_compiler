# Research: sources/bpf-next/include/dt-bindings/power/allwinner,sun60i-a733-pck-600.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/power/allwinner,sun60i-a733-pck-600.h`
Purpose: Sun60i A733 PCK-600 domain IDs. Important symbols: video, display, NPU, GPU, PCIe, USB2, and VO domains. Dependencies: none. Integration: DTS power-domain phandles use these indices against the matching driver. Risks/study: `PD_GPU_TOP` and `PD_GPU_CORE` split the GPU domain, which is useful to remember when reviewing consumer power dependencies.
