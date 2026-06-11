# Research: sources/bpf-next/drivers/hwmon/k8temp.c

Source group: `group-001886-b998161f702f`
Grouped report: `Docs/researches/groups/group-001886-b998161f702f_research.md`

## `sources/bpf-next/drivers/hwmon/k8temp.c`
- Purpose: older AMD K8 temperature monitor using northbridge PCI config registers and selector bits to read multiple core/place sensors.
- Important symbols/config: `TEMP_FROM_REG`, `REG_TEMP`, selector bits `SEL_PLACE` / `SEL_CORE`, `struct k8temp_data`, and `is_rev_g_desktop()` for extra temperature offset logic.
- Dependencies/integration: PCI config-space reads/writes, CPU model/stepping/brand extraction from `boot_cpu_data`, mutex-protected selector switching, and hwmon `with_info`.
- Risks: probe uses heuristic “nonzero temp byte” checks to decide whether alternate sensors exist; RevF/RevG invert selector semantics (`swap_core_select`); desktop RevG gets a fixed `21000` mC offset; warning mentions erratum 141, so reported channels can be suspect.
- Study notes: the four exposed temp channels are derived from two selector dimensions, not four independent sensors. The probe sequence intentionally toggles selector bits to discover which combinations are actually usable.
