# Research: sources/bpf-next/include/dt-bindings/reset/xlnx-zynqmp-resets.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/reset/xlnx-zynqmp-resets.h`
ZynqMP reset ID list used by firmware-mediated reset control. It assigns dense small integers for PCIe, CPU power/reset sequencing, peripheral buses, USB reset flavors, PLLs, PL GPO resets, and PS/PL aggregate resets. Study note: `*_PWRON` and `*_PL*` entries indicate this namespace mixes power-sequencing-style controls with classic peripheral resets.
