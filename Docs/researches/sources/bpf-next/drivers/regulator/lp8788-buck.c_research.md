# Research: sources/bpf-next/drivers/regulator/lp8788-buck.c

Source group: `group-003125-7b0f05bc91fd`
Grouped report: `Docs/researches/groups/group-003125-7b0f05bc91fd_research.md`

## `sources/bpf-next/drivers/regulator/lp8788-buck.c`
LP8788 buck-side child driver handling four bucks, with DVS GPIO support for BUCK1/2 and straightforward regmap-backed BUCK3/4. Important logic is dynamic VOUT register selection (`lp8788_select_buck_vout_addr()`), DVS GPIO initialization/fallback to register control, mode control via `LP8788_BUCK_PWM`, and startup-time decoding. It depends on parent `struct lp8788`, platform DVS data, GPIOs, and helper functions provided by the MFD layer (`lp8788_read_byte`, `lp8788_update_bits`). Risks: BUCK1/2 voltage state depends on external pin levels or DVS selector bits, so read/write semantics are more complex than normal `vsel_reg`; incorrect platform GPIO wiring silently changes which VOUT register software actually touches.
