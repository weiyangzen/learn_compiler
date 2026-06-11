# Research: sources/bpf-next/include/linux/powercap.h

Source group: `group-003802-8d7deb1463f2`
Grouped report: `Docs/researches/groups/group-003802-8d7deb1463f2_research.md`

## `sources/bpf-next/include/linux/powercap.h`
Defines the powercap sysfs framework: control types, zones, constraints, and their callback contracts. Important structs are `powercap_control_type`, `powercap_zone`, `powercap_zone_constraint`, plus their ops tables and register/unregister APIs; the framework builds hierarchical devices with optional power/energy monitoring and limit windows. Integration role is a generic policy/telemetry layer for technologies like RAPL; risks are ownership/lifetime semantics (`allocated`, `release` callbacks), parent/child unregister ordering, and mandatory-vs-optional constraint callbacks.
