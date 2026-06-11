# Research: sources/bpf-next/tools/lib/thermal/include/thermal.h

Source group: `group-004430-7b1fd952778e`
Grouped report: `Docs/researches/groups/group-004430-7b1fd952778e_research.md`

## `sources/bpf-next/tools/lib/thermal/include/thermal.h`
Purpose: public libthermal API and data model. Important symbols: callback tables `thermal_sampling_ops` / `thermal_events_ops`, data structs `thermal_zone`, `thermal_trip`, `thermal_threshold`, `thermal_cdev`, handler-forward declaration, iterator helpers, discovery/init APIs, and all command/event/sampling entrypoints. Dependencies/integration: exposes kernel `linux/thermal.h` constants and uses default symbol visibility for exported functions; this header defines the ABI consumed by libthermal users. Risks/study notes: list/sentinel contracts are part of the API (`id == -1`, `temperature == INT_MAX`); consumers must manage lifetime of returned arrays and callback reentrancy themselves.
