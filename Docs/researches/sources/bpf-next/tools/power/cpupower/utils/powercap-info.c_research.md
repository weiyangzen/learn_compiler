# Research: sources/bpf-next/tools/power/cpupower/utils/powercap-info.c

Source group: `group-004565-a5c82619c728`
Grouped report: `Docs/researches/groups/group-004565-a5c82619c728_research.md`

## `sources/bpf-next/tools/power/cpupower/utils/powercap-info.c`
Implements `cpupower powercap-info`, currently read-only despite the presence of a stub `cmd_cap_set`. Important logic is `powercap_show`, which reads the driver name, enabled state, builds the zone tree, and prints each zone via `powercap_print_one_zone`. Dependencies are the `powercap.h` API and shared i18n helpers. Integration role is the user-facing introspection tool for powercap domain hierarchy and capabilities. Risks: `--all` sets a global `powercap_show_all` flag but no visible code uses it, so the option is presently inert.
