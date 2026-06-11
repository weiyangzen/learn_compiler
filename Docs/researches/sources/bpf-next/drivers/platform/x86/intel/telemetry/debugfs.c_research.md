# Research: sources/bpf-next/drivers/platform/x86/intel/telemetry/debugfs.c

Source group: `group-003087-96f5bdb6b06e`
Grouped report: `Docs/researches/groups/group-003087-96f5bdb6b06e_research.md`

## `sources/bpf-next/drivers/platform/x86/intel/telemetry/debugfs.c`
Apollo Lake/Goldmont-focused debugfs frontend that decodes telemetry event logs into human-readable SoC state, power-gating, wake, and suspend statistics. It depends on the generic telemetry core API, PMC helpers, static per-platform event metadata tables, and PM notifiers; integration is a late init debugfs tree under `telemetry/`. Risks/study notes: decoding is rigidly table-driven for specific event IDs, several paths assume platform capabilities implicitly, and suspend accounting includes firmware-counter workarounds that are useful to study for hardware errata handling.
