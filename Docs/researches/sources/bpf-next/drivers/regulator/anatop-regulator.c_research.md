# Research: sources/bpf-next/drivers/regulator/anatop-regulator.c

Source group: `group-003121-a77d3643cfbe`
Grouped report: `Docs/researches/groups/group-003121-a77d3643cfbe_research.md`

## `sources/bpf-next/drivers/regulator/anatop-regulator.c`
- Freescale/NXP ANATOP regulator driver using a syscon-backed regmap and DT-provided register layout. It is generic: the DT node describes where the control bits live and what voltage range they encode.
- Core symbols are `struct anatop_regulator`, `anatop_regmap_*` helpers, and the two ops sets: generic `anatop_rops` and “core” `anatop_core_rops`. Core regulators model enable/disable/bypass by special voltage-selector values (`LDO_POWER_GATE`, `LDO_FET_FULL_ON`).
- Dependencies: syscon/regmap from the parent ANATOP node, OF properties such as `anatop-reg-offset`, voltage-field metadata, optional delay-field metadata, and regulator core helpers.
- Integration role: probe constructs a `regulator_desc` entirely from DT, reads initial selector state for “core” rails, caches selector/bypass state in software, and optionally enables classic enable-bit handling for non-core rails.
- Risks/quirks: the global mutable `anatop_rops` struct is patched in probe when `anatop-enable-bit` exists, which can affect all later instances; several default-selector fallbacks are hardcoded for named rails (`vddpu`, `vddpcie`); bypass and disabled states are tracked partly in software, so consistency with bootloader state matters.
- Study notes: this is a strong example of a DT-described regulator where the driver is mostly an adapter around regulator core regmap helpers plus a few ANATOP-specific state rules.
