# Research: sources/bpf-next/drivers/video/fbdev/via/via_clock.c

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/via_clock.c`
Purpose: chip-family-specific clock/PLL programming layer that fills a `struct via_clock` vtable with the right encoders and register sequences. Important symbols: PLL encoders (`cle266_encode_pll`, `k800_encode_pll`, `vx855_encode_pll`), primary/secondary/engine set helpers, clock/PLL state setters, clock-source mux functions, dummy/noop fallbacks, and `via_clock_init()`. Dependencies/integration: uses `via_write_reg*` and `VIA_STATE_*`; higher-level chip code can select clock operations without scattering chip checks. Risks/study notes: undocumented paths intentionally log “slap VIA” warnings and leave some operations dummy on older chips; OLPC overrides clock-state setters to avoid suspend-related corruption.
