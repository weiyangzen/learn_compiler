# Research: sources/bpf-next/arch/arm64/boot/dts/cix/sky1-power.h

Source group: `group-000720-63584f75711c`
Grouped report: `Docs/researches/groups/group-000720-63584f75711c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/cix/sky1-power.h`
Purpose: SKY1 power-domain ID bindings for use in DT power-domain references. Key symbols are `SKY1_PD_*` values `0..21` covering audio, PCIe, display, VPU/NPU, ISP, and GPU domains; the main risk is renumbering or semantic drift because DT consumers will depend on these exact IDs.
