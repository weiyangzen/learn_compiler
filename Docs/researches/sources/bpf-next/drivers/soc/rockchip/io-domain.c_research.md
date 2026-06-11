# Research: sources/bpf-next/drivers/soc/rockchip/io-domain.c

Source group: `group-003293-c7db378656bd`
Grouped report: `Docs/researches/groups/group-003293-c7db378656bd_research.md`

## `sources/bpf-next/drivers/soc/rockchip/io-domain.c`
Purpose: Maintains SoC IO-domain voltage selection bits in sync with supply regulators to avoid overvoltage damage.

Important symbols/configuration: `struct rockchip_iodomain_soc_data` provides GRF offset, supply-name mapping, optional init hook, and optional custom write function. Generic `rockchip_iodomain_write()` writes a bit per rail with high-word mask semantics; RK3568 uses `rk3568_iodomain_write()` because its registers are split/nonuniform. `rockchip_iodomain_notify()` handles pre/post/abort voltage-change events and updates the domain before increases. Probe resolves the GRF regmap, acquires optional regulators, validates initial voltage, writes the initial domain config, and registers regulator notifiers.

Dependencies/integration: Regulator framework, syscon/regmap, DT `compatible` and optional parent syscon or legacy `rockchip,grf` phandle.

Risks/study notes: This is safety-critical: voltages above `MAX_VOLTAGE_3_3` are treated as potentially SoC-damaging. Notification ordering logic is subtle and depends on regulator event semantics. Optional-supply handling means absent rails are simply ignored, which is correct for partial domains but easy to misread.
