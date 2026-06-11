# Research: sources/bpf-next/drivers/bus/qcom-ebi2.c

Source group: `group-001079-cd48924e997c`
Grouped report: `Docs/researches/groups/group-001079-cd48924e997c_research.md`

## `sources/bpf-next/drivers/bus/qcom-ebi2.c`
- Purpose: Qualcomm EBI2/XMEM bus configurator. It enables selected chip selects, programs per-CS SLOW/FAST timing registers from DT child properties, then populates child devices.
- Important symbols: `struct cs_data`, `struct ebi2_xmem_prop`, `cs_info[]`, `xmem_props[]`, `qcom_ebi2_setup_chipselect()`, and `qcom_ebi2_probe()`.
- Dependencies/integration: relies on two clocks (`ebi2x`, `ebi2`), two MMIO resources (main and XMEM), DT child nodes with `reg` and `qcom,xmem-*` properties, and OF child population.
- Risks/study notes: probe has no remove path, so clocks remain enabled for device lifetime; early returns from the child loop bypass clock cleanup; property handling is straightforward but silent on missing properties except debug logs, so effective timing comes entirely from register reset defaults when DT is sparse.
