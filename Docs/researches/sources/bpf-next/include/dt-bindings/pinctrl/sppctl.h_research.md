# Research: sources/bpf-next/include/dt-bindings/pinctrl/sppctl.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/pinctrl/sppctl.h`
Purpose: Generic Sunplus pinctrl packing and flag definitions. Important symbols: group type bits (`IOP_G_*`, `SPPCTL_PCTL_G_*`), per-line flags (`SPPCTL_PCTL_L_*`), and `SPPCTL_IOPAD(pin, typ, fun, flg)` packing four 8-bit fields into a 32-bit value. Dependencies: none. Integration: SP7021 and similar DTS files build encoded pad descriptors with these macros. Risks/study: the field layout is the ABI; downstream drivers must unpack exactly as documented.
