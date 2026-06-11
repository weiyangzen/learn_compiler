# Research: sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_sdlb.c

Source group: `group-002594-7a376fdc1e62`
Grouped report: `Docs/researches/groups/group-002594-7a376fdc1e62_research.md`

## `sources/bpf-next/drivers/net/ethernet/microchip/sparx5/sparx5_sdlb.c`
- Purpose: SDLB/leaky-bucket group management for service policers and PSFP flow meters.
- Important symbols: global `sdlb_groups[]` presets max rates/burst/frame size; `sparx5_sdlb_pup_token_get()` converts rate to tokens; linked-list helpers manage LB membership per group; `sparx5_sdlb_group_get_by_rate()` picks a group with spare capacity; `sparx5_sdlb_group_init()` programs group-wide intervals and thresholds.
- Dependencies: ANA_AC_SDLB registers, chip clock-period helper, and variant ops for retrieving group records.
- Integration role: policer/PSFP code uses this as the hardware resource layer for per-flow metering; group init is called from `sparx5_psfp_init()`.
- Risks: `sparx5_sdlb_group_get_count()` counts links until self-loop and returns count excluding the terminal element, so capacity logic must match that convention; group selection returns the first group where `rate_bps < max_rate`, not `<=`, which matters at exact limits.
- Study notes: group membership is represented as hardware-linked circular lists; enabling/disabling a group is just toggling PUP enable after relinking first/next pointers.
