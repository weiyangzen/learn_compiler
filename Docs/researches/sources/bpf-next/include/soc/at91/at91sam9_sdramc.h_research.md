# Research: sources/bpf-next/include/soc/at91/at91sam9_sdramc.h

Source group: `group-003846-a6d6b1b550c9`
Grouped report: `Docs/researches/groups/group-003846-a6d6b1b550c9_research.md`

## `sources/bpf-next/include/soc/at91/at91sam9_sdramc.h`
Equivalent style header for the older AT91 SDRAMC. It defines offsets (`MR`, `TR`, `CR`, `LPR`, `IER/IDR/IMR/ISR`, `MDR`) plus geometry, CAS, bank count, bus width, timing, and low-power mode masks.

Integration role is raw SDRAM controller programming for SDR-only devices. Compared with `at91sam9_ddrsdr.h`, this is simpler and has interrupt/status definitions (`AT91_SDRAMC_RES`). Risk is confusing the two controllers: similarly named fields exist but are not interchangeable. Study note: this header is a good boundary marker between SDRAMC and DDRSDRC hardware generations.
