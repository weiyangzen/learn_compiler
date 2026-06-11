# Research: sources/bpf-next/include/linux/power/bq24735-charger.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/power/bq24735-charger.h`
Defines `struct bq24735_platform` with charge/input current/voltage, exported supply name, external-control flag, and `supplied_to` metadata. It depends on power-supply types. Integration role is platform provisioning for the bq24735 charger driver; risk is mostly conventional C ABI fragility around raw pointers and count fields (`supplied_to`/`num_supplicants`).
