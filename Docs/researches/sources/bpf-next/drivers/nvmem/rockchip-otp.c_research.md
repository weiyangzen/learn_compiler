# Research: sources/bpf-next/drivers/nvmem/rockchip-otp.c

Source group: `group-002939-02b4062927b4`
Grouped report: `Docs/researches/groups/group-002939-02b4062927b4_research.md`

## `sources/bpf-next/drivers/nvmem/rockchip-otp.c`
Newer Rockchip OTP driver with SoC data table (`struct rockchip_data`) for region size, read offset, word size, clocks, and low-level read routine. `rockchip_otp_read()` is the common entrypoint: it enables a bulk clock set, shifts offsets by `read_offset`, handles unaligned byte requests by staging whole `u16`/`u32` words into a temp buffer, and dispatches to `px30_otp_read()`, `rk3568_otp_read()`, or `rk3588_otp_read()`. Risks/study notes: global static `otp_config` is probe-mutated, ECC/reset sequencing differs per generation, and the `rk3568_otp_read()` path stores `readl()` results into a `u16 *` buffer, so it assumes only the low 16 bits are meaningful.
