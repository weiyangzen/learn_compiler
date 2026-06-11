# Research: sources/bpf-next/drivers/hwmon/k10temp.c

Source group: `group-001886-b998161f702f`
Grouped report: `Docs/researches/groups/group-001886-b998161f702f_research.md`

## `sources/bpf-next/drivers/hwmon/k10temp.c`
- Purpose: AMD Family 10h+ CPU temperature monitor, extended for Zen-era package (`Tctl`), die (`Tdie`), and CCD (`TccdN`) readings.
- Important symbols/config: `struct k10temp_data`, function pointers `read_htcreg` / `read_tempreg`, `get_raw_temp()`, `k10temp_get_ccd_support()`, `tctl_offset_table[]`, `show_temp` bitmask, and module param `force` for erratum 319 systems.
- Dependencies/integration: PCI function-3 binding, AMD SMN access (`amd_smn_read`) for Zen, CPU family/model inspection through `boot_cpu_data`, and hwmon `with_info` registration.
- Risks: CCD register formulas are explicitly noted as derived from external experimentation rather than datasheets; family/model tables are hand-maintained and easy to drift; erratum 319 can make readings unreliable; negative temperatures are only preserved for a special 3255 CPU case.
- Study notes: `show_temp` is the central capability mask. Probe chooses one of three register-access strategies (plain PCI, indexed NB access for some F15h, SMN for Zen) and conditionally exposes `Tdie` and `Tccd*`.
