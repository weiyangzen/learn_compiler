# Research: sources/bpf-next/include/dt-bindings/pinctrl/amlogic,pinctrl.h

Source group: `group-003733-d4710d24bb45`
Grouped report: `Docs/researches/groups/group-003733-d4710d24bb45_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/amlogic,pinctrl.h`
Purpose: Amlogic bank IDs and a compact pinmux encoding macro. Important symbols: `AMLOGIC_GPIO_*` bank numbers for normal and special banks, and `AML_PINMUX(bank, offset, mode)`. Dependencies/integration: used by Amlogic pinctrl bindings to pack bank/offset/mode into one integer. Risks/study notes: the encoding is custom bit packing; users must pass bank-local offsets, not global GPIO numbers.
