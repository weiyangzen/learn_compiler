# Research: sources/bpf-next/drivers/rapidio/switches/idt_gen2.c

Source group: `group-003119-eb81e2af99aa`
Grouped report: `Docs/researches/groups/group-003119-eb81e2af99aa_research.md`

## `sources/bpf-next/drivers/rapidio/switches/idt_gen2.c`
- Purpose: device-specific support for IDT CPS Gen2 RapidIO switches, especially routing-table operations, domain access, error-management initialization/handling, and an `errlog` sysfs file.
- Important symbols: route ops `idtg2_route_add_entry/get_entry/clr_table`; domain ops `idtg2_set_domain/get_domain`; EM hooks `idtg2_em_init` and `idtg2_em_handler`; sysfs helper `idtg2_sysfs`; probe/remove install `idtg2_switch_ops` onto `rdev->rswitch`.
- Dependencies: plugged into generic switch abstraction from `rio.c`; uses many family-specific register offsets/macros plus standard RapidIO config accessors.
- Integration role: overrides generic route-table manipulation for Gen2 hardware and adds device-specific EM setup invoked from `rio-scan.c` after enumeration.
- Risks: EM init writes many broadcast/per-port/lane control registers and assumes device model variants by DID; route-table clear logic is Gen2-specific and encodes default/no-route translation conventions (`0xde`/`0xdf`); sysfs `errlog` drains hardware log by repeated reads.
- Study notes: compare its EM responsibilities with the generic port-write recovery in `rio.c`; the split is “device-specific capture/report setup here, common reaction path in core”.
