# Research: sources/bpf-next/drivers/clk/rockchip/clk-inverter.c

Source group: `group-001165-265a2ced814e`
Grouped report: `Docs/researches/groups/group-001165-265a2ced814e_research.md`

## `sources/bpf-next/drivers/clk/rockchip/clk-inverter.c`
- Purpose: exposes a 1-bit clock phase inverter as a clock whose phase is either `0` or `180` degrees.
- Important symbols: `struct rockchip_inv_clock`; `rockchip_inv_get_phase()` / `rockchip_inv_set_phase()`; registration helper `rockchip_clk_register_inverter()`.
- Dependencies/config: CCF phase ops, MMIO access, optional HIWORD mask semantics, caller-provided lock for RMW mode.
- Integration role: small utility clock type used where hardware expresses phase inversion as a single bit rather than a full phase selector.
- Risks: only multiples of 180 are accepted; any other phase returns `-EINVAL`. Non-HIWORD path assumes `lock` is valid because it performs explicit locking.
- Study notes: `set_phase()` writes `val` directly into the selected bit position, so the encoding is strictly boolean inversion.
