# Research: sources/bpf-next/include/linux/of_platform.h

Source group: `group-003794-6514b2114d5b`
Grouped report: `Docs/researches/groups/group-003794-6514b2114d5b_research.md`

## `sources/bpf-next/include/linux/of_platform.h`
- DT-to-platform-device population API. It allocates/registers `platform_device`s from tree nodes and supports auxdata-based naming/platform-data overrides.
- Important symbols/config: `struct of_dev_auxdata`, `OF_DEV_AUXDATA`, `of_device_alloc()/add()/register()`, `of_find_device_by_node()`, `of_platform_bus_probe()`, `of_platform_populate()`, `of_platform_default_populate()`, and devm depopulate/populate helpers. Creation/population paths require `CONFIG_OF_ADDRESS`.
- Dependencies/integration: bridges OF nodes into Linux’s platform bus. `of_dev_auxdata` is explicitly documented as compatibility glue for legacy naming/platform_data consumers.
- Risks/study notes: auxdata use is described as last resort, which matters for architectural cleanup. Disabled-config stubs return `-ENODEV` or `NULL`, letting higher-level bus code compile without DT support.
