# Research: sources/bpf-next/drivers/char/hw_random/rockchip-rng.c

Source group: `group-001084-3024d23d1645`
Grouped report: `Docs/researches/groups/group-001084-3024d23d1645_research.md`

## `sources/bpf-next/drivers/char/hw_random/rockchip-rng.c`
Multi-generation Rockchip TRNG driver supporting three distinct IPs (`rk3568`, `rk3576`, `rk3588`) through a `rk_rng_soc_data` vtable that selects init/read/cleanup logic, quality, and reset policy. Dependencies include bulk clocks, optional reset arrays, runtime PM, and register-polling helpers; the SoC-specific read paths either trigger a request and poll ready bits or directly pull 32 bytes from hardware output registers. Risks/study notes: the `rk3588` version check error message prints the register offset macro (`TRNG_V1_VERSION`) instead of the expected version code macro, and this file is a good study target for how one Linux driver normalizes several incompatible TRNG blocks under one hw_random-facing interface.
