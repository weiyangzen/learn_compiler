# Research: sources/bpf-next/arch/arm64/boot/dts/cix/sky1-pinfunc.h

Source group: `group-000720-63584f75711c`
Grouped report: `Docs/researches/groups/group-000720-63584f75711c_research.md`

## `sources/bpf-next/arch/arm64/boot/dts/cix/sky1-pinfunc.h`
Purpose: large Cix SKY1 pinmux binding header encoding pad/function selections as `(pad_index << 8 | func)` values across `s5` and `s0` pad groups. Integration is with DTS pinctrl nodes and the SKY1 pinctrl driver/binding, and the main risks are human-error in a very large generated-looking table, collisions/misuse of multifunction pads, and the need to treat these numeric encodings as DTS ABI.
