# Research: sources/bpf-next/drivers/net/ethernet/mscc/vsc7514_regs.c

Source group: `group-002600-cf3392c24524`
Grouped report: `Docs/researches/groups/group-002600-cf3392c24524_research.md`

## `sources/bpf-next/drivers/net/ethernet/mscc/vsc7514_regs.c`
- Purpose: Defines VSC7514 register field descriptors, per-target register maps, and VCAP field/property metadata used by the Ocelot core.
- Important symbols/configuration: `vsc7514_regfields[]` maps symbolic regfields to bit positions; `vsc7514_regmap[]` binds hardware targets to address tables; `vsc7514_vcap_{es0,is1,is2}_{keys,actions}` describe bit offsets/widths for filter/action fields; `vsc7514_vcap_props[]` provides per-block action type widths, action table shapes, target IDs, and field tables.
- Dependencies: Consumed by `ocelot_vsc7514.c` and `ocelot_vcap.c`; depends on SoC register/VCAP enums from `<soc/mscc/...>`.
- Integration role: This is the ABI description of the chip for the driver: register topology plus TCAM field layout.
- Risks: Any field offset mismatch corrupts hardware programming silently. Comments already note at least one manual/documentation discrepancy in IS1 action shifts.
- Study notes: For VCAP debugging, this file is the authoritative bit layout reference. Pair field offsets here with `vcap_key_set()`/`vcap_action_set()` callsites in `ocelot_vcap.c`.
