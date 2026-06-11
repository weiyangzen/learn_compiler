# Research: sources/bpf-next/include/linux/mfd/rohm-bd96802.h

Source group: `group-003780-4aef389a097d`
Grouped report: `Docs/researches/groups/group-003780-4aef389a097d_research.md`

## `sources/bpf-next/include/linux/mfd/rohm-bd96802.h`
Defines BD96802 IRQ numbers only, intentionally reusing BD96801 register and mask definitions because BD96802 is a reduced-function derivative. Integration role is ABI cleanup: it avoids gaps in interrupt numbering for a part with fewer bucks/LDOs while keeping common low-level register handling elsewhere. Risk is silent divergence if BD96802 hardware later deviates from BD96801 beyond IRQ topology, since this header assumes register/mask compatibility.
