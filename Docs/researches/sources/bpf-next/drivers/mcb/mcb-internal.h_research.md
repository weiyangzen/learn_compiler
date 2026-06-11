# Research: sources/bpf-next/drivers/mcb/mcb-internal.h

Source group: `group-002073-7dadae4a5a4d`
Grouped report: `Docs/researches/groups/group-002073-7dadae4a5a4d_research.md`

## `sources/bpf-next/drivers/mcb/mcb-internal.h`
- Internal Chameleon format definitions shared by parser and carrier drivers. It defines vendor/device IDs, table magic/constants, descriptor types, bus types, and the raw descriptor/header layouts.
- Key symbols: `struct chameleon_fpga_header`, `struct chameleon_gdd`, `struct chameleon_bdd`, `struct chameleon_bar`, plus extraction macros like `GDD_IRQ()`, `GDD_DEV()`, `GDD_BAR()`, and `BAR_CNT()`.
- Risks/study notes: `struct chameleon_bdd` uses packed C bitfields, which are layout-sensitive and usually avoided for stable binary formats; in this subset bridge descriptors are declared but not meaningfully consumed, so `chameleon_bdd` is mostly a format placeholder.
