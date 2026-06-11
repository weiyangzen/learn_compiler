# Research: sources/bpf-next/arch/mips/bcm63xx/dev-rng.c

Source group: `group-000768-cdd27867ef76`
Grouped report: `Docs/researches/groups/group-000768-cdd27867ef76_research.md`

## `sources/bpf-next/arch/mips/bcm63xx/dev-rng.c`
Purpose: register BCM63xx hardware RNG device on BCM6368. Important symbols: `bcm63xx_rng_register()` as `arch_initcall`. Dependencies: regset address helper, platform device core. Integration: unconditional initcall but SoC-gated internally. Study note: very small single-resource wrapper.
