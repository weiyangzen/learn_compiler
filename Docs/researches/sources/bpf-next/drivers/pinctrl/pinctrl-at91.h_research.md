# Research: sources/bpf-next/drivers/pinctrl/pinctrl-at91.h

Source group: `group-003017-6e57b18f17d1`
Grouped report: `Docs/researches/groups/group-003017-6e57b18f17d1_research.md`

## `sources/bpf-next/drivers/pinctrl/pinctrl-at91.h`
- Purpose: pure register-definition header for AT91/SAMA5/SAM9X60 PIO blocks; no logic, but it defines the ABI the matching driver code uses for MMIO offsets and bitfields.
- Important symbols: `PIO_*` register offsets for enable/disable, input/output state, interrupt, pull-up/down, debounce, mux select, Schmitt trigger, and SoC-specific drive/slew registers like `SAMA5D3_PIO_DRIVER1`, `AT91SAM9X5_PIO_DRIVER1`, `SAM9X60_PIO_SLEWR`.
- Configuration details: aliases such as `PIO_ASR`/`PIO_ABCDSR1` and `PIO_BSR`/`PIO_ABCDSR2` encode hardware variants where the same offsets mean different mux schemes.
- Dependencies/integration: intended to be included by AT91 pinctrl/gpio drivers; consumers must know which SoC variant supports which subset.
- Risks/study notes: variant-specific aliasing is the main trap; using `PIO_ASR` semantics on hardware that expects `ABCDSR*` selection would silently program the wrong mux behavior.
