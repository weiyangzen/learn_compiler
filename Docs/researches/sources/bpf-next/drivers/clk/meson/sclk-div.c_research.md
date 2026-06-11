# Research: sources/bpf-next/drivers/clk/meson/sclk-div.c

Source group: `group-001115-dcd74d1b5cb5`
Grouped report: `Docs/researches/groups/group-001115-dcd74d1b5cb5_research.md`

## `sources/bpf-next/drivers/clk/meson/sclk-div.c`
- Purpose/integration: Implements a reusable “sample clock generator divider” clock op set, `meson_sclk_div_ops`, for Meson hardware where register value `0` means disabled and nonzero values are zero-based dividers. Supports optional duty-cycle programming for LR-clock variants through `meson_sclk_div_data`.
- Important details/risks: Core logic caches divider/duty state in software (`cached_div`, `cached_duty`) and only writes hardware on enable or active rate changes; `determine_rate` may round parent rates if `CLK_SET_RATE_PARENT` is set. The duty-cycle math depends on `hi` being applicable and on divider values never dropping below 2; mis-sized `parm` fields or stale cached state across firmware/bootloader changes are the main study points.
