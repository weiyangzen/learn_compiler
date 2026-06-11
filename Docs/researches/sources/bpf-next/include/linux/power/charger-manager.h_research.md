# Research: sources/bpf-next/include/linux/power/charger-manager.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/power/charger-manager.h`
Defines the charger-manager framework’s cable/regulator/manager descriptors used to coordinate multiple chargers, extcon state, battery polling, thermal limits, and an aggregate power-supply view. Key objects are `charger_cable`, `charger_regulator`, `charger_desc`, and `charger_manager`; dependencies include power_supply, extcon, alarmtimer, and optional thermal support. Integration-wise it is a policy layer above individual charger/fuel-gauge drivers; study risks are cross-object pointer wiring, suspend/charging duration policy fields, and extcon-notifier-driven enable/disable behavior.
