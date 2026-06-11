# Research: sources/bpf-next/drivers/i2c/busses/i2c-rk3x.c

Source group: `group-001914-c8ead56650f4`
Grouped report: `Docs/researches/groups/group-001914-c8ead56650f4_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-rk3x.c`
- Purpose/integration: Rockchip RK3xxx I2C master driver with interrupt-driven and atomic polling transfer paths, plus SoC-specific timing calculation and optional GRF mux programming to switch controllers into the newer interface mode.
- Important symbols/config: `struct rk3x_i2c` carries transfer state and a spinlock-protected state machine (`STATE_START/READ/WRITE/STOP`); `rk3x_i2c_setup()` can collapse a short write followed by read into hardware-assisted register read mode using `MRXADDR/MRXRADDR`; timing comes from `rk3x_i2c_v0_calc_timings()` or `rk3x_i2c_v1_calc_timings()` chosen by `soc_data`.
- Risks/study notes: repeated start is emulated by resetting internal controller state rather than real hardware repeated-start support; clock notifier handling rewrites dividers around rate changes and can reject new clock rates; review IRQ handlers and timeout fallback in `rk3x_i2c_xfer_common()` because errors force manual STOP without waiting for an interrupt.
