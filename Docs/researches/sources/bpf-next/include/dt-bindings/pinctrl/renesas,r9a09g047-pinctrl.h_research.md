# Research: sources/bpf-next/include/dt-bindings/pinctrl/renesas,r9a09g047-pinctrl.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/renesas,r9a09g047-pinctrl.h`
Purpose: RZ/G3E-specific pinctrl façade over the shared RZG2L encoding. Important symbols: `RZG3E_P*` port constants plus `RZG3E_PORT_PINMUX` and `RZG3E_GPIO`. Dependencies: includes `rzg2l-pinctrl.h`. Integration: DTS gets SoC-specific port labels while the underlying packed format stays the RZG2L ABI. Risks/study: token-pasting macros (`P##b`) mean callers must use the exact suffix form shown in the header.
