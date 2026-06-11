# Research: sources/bpf-next/include/dt-bindings/clock/am4.h

Source group: `group-003720-1c67030d286f`
Grouped report: `Docs/researches/groups/group-003720-1c67030d286f_research.md`

## `sources/bpf-next/include/dt-bindings/clock/am4.h`
AM4 counterpart to `am3.h`, again using per-domain base offsets and `*_CLKCTRL_INDEX()` math to derive indices for many modules. Its role is the same TI clockctrl ABI, and the main study note is that correctness depends more on choosing the right offset family than on the individual constant names.
