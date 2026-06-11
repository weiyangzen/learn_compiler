# Research: sources/bpf-next/drivers/platform/surface/aggregator/bus.h

Source group: `group-003076-9c36fd77d95d`
Grouped report: `Docs/researches/groups/group-003076-9c36fd77d95d_research.md`

## `sources/bpf-next/drivers/platform/surface/aggregator/bus.h`
- Purpose: tiny configuration wrapper exposing bus registration APIs only when `CONFIG_SURFACE_AGGREGATOR_BUS` is enabled.
- Important symbols: `ssam_bus_register()` and `ssam_bus_unregister()`, with stubbed no-op inlines when the bus is disabled.
- Integration role: lets `core.c` unconditionally call bus setup/teardown without scattering `#ifdef`s.
- Study notes: this is standard kernel optional-subsystem plumbing; behavior is compile-time gated, not runtime gated.
