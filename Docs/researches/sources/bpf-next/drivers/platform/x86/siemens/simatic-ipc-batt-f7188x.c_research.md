# Research: sources/bpf-next/drivers/platform/x86/siemens/simatic-ipc-batt-f7188x.c

Source group: `group-003091-bcec58ed085f`
Grouped report: `Docs/researches/groups/group-003091-bcec58ed085f_research.md`

## `sources/bpf-next/drivers/platform/x86/siemens/simatic-ipc-batt-f7188x.c`
- Purpose: Nuvoton/F7188X-based adapter for Siemens CMOS battery monitoring, selecting among several GPIO layouts based on `platform_data.devmode`.
- Important symbols/configuration: three lookup tables (`227g`, `bx_39a`, `bx_59a`); `batt_lookup_table` is chosen in probe by `SIMATIC_IPC_DEVICE_*` enum.
- Dependencies/integration: relies on common battery core, F7188X GPIO, and sometimes Intel pinctrl GPIOs for the third “meter” line.
- Risks: uses a module-global `batt_lookup_table`, so it assumes one active device/layout at a time; unsupported `devmode` returns `-ENODEV`.
- Study notes: unlike the other adapters, this one contains real selection logic instead of being a fixed wrapper.
