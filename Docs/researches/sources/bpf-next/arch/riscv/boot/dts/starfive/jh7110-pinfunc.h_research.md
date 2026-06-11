# Research: sources/bpf-next/arch/riscv/boot/dts/starfive/jh7110-pinfunc.h

Source group: `group-000855-c142b145cda8`
Grouped report: `Docs/researches/groups/group-000855-c142b145cda8_research.md`

## `sources/bpf-next/arch/riscv/boot/dts/starfive/jh7110-pinfunc.h`
Purpose: large pinmux binding header encoding JH7110 GPIO/pin function selections and signal IDs.

Important symbols/configuration: packers `GPIOMUX()` and `PINMUX()` define bit layout; long enumerations of `GPOUT_*`, `GPOEN_*`, `GPI_*` for system and always-on IOMUX domains.

Dependencies/integration: intended for DTS pinctrl nodes/macros; the encoded fields match hardware mux register format.

Risks: this is effectively ABI for DT sources. Misusing `dout/doen/din/function/gpio` packing silently misconfigures pins. Numeric values are hardware-specific and extensive.

Study notes: understand the header comment first; the macros compress multiple mux dimensions into one cell value.
