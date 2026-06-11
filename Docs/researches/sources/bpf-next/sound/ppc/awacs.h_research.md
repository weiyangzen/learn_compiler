# Research: sources/bpf-next/sound/ppc/awacs.h

Source group: `group-004261-f7c084300ef7`
Grouped report: `Docs/researches/groups/group-004261-f7c084300ef7_research.md`

## `sources/bpf-next/sound/ppc/awacs.h`
- Purpose: register layout and bit definitions for AWACS/Screamer codec/control hardware.
- Important symbols: `struct awacs_regs`, codec control/status masks, mux/gain/volume bitfields, sample-rate encodings, port-sense bits, and Screamer-specific mic boost definitions.
- Dependencies: consumed by `pmac.c` and `awacs.c`.
- Integration role: defines the MMIO contract for the PowerMac AWACS backend and the cached `awacs_reg[]` fields manipulated throughout the driver.
- Risks: many macros overlap semantically across machine variants; misuse of shift/mask pairs would silently program wrong mixer routes.
- Study notes: the file mixes generic control-register bits with address-specific codec-register field definitions; `MASK_PAROUT*` and port-sense bits are especially platform-specific.
