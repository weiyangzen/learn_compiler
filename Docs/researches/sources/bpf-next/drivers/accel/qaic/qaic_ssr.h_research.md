# Research: sources/bpf-next/drivers/accel/qaic/qaic_ssr.h

Source group: `group-001015-f05e5d6d1fde`
Grouped report: `Docs/researches/groups/group-001015-f05e5d6d1fde_research.md`

## `sources/bpf-next/drivers/accel/qaic/qaic_ssr.h`
- Purpose: SSR public interface.
- Important symbols/configuration: register/unregister/init/cleanup declarations for SSR support.
- Integration role: lets the core driver initialize the SSR dump buffer and register the MHI SSR sidecar driver.
- Study notes: tiny header, but the API makes SSR a first-class lifecycle component.
