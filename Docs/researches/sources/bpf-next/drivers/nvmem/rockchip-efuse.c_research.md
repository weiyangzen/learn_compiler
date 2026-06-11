# Research: sources/bpf-next/drivers/nvmem/rockchip-efuse.c

Source group: `group-002939-02b4062927b4`
Grouped report: `Docs/researches/groups/group-002939-02b4062927b4_research.md`

## `sources/bpf-next/drivers/nvmem/rockchip-efuse.c`
Rockchip eFuse driver with three SoC-specific read implementations: byte-serial RK3288 style, auto-read RK3328 style, and 32-bit burst RK3399 style. Match data directly stores the `reg_read` function pointer; probe maps registers, gets `pclk_efuse`, sets `econfig.size` from DT `rockchip,efuse-size` or resource size, and registers as read-only OTP NVMEM. Risks/study notes: global static `econfig` is mutated in probe, RK3328 exposes only the non-secure tail by adding `RK3328_SECURE_SIZES` internally, and the RK3328 completion check is a single status sample after `udelay(4)` rather than a poll loop.
