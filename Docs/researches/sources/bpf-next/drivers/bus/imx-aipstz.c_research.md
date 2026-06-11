# Research: sources/bpf-next/drivers/bus/imx-aipstz.c

Source group: `group-001077-4c09f40a1199`
Grouped report: `Docs/researches/groups/group-001077-4c09f40a1199_research.md`

## `sources/bpf-next/drivers/bus/imx-aipstz.c`
- Purpose: initializes i.MX AIPSTZ bridge access-control registers to a platform default, restores them after runtime resume, and populates child platform devices.
- Important symbols: `struct imx_aipstz_config`, `imx_aipstz_apply_default()`, `imx_aipstz_probe()`, runtime PM ops, `imx8mp_aipstz_default_cfg`.
- Dependencies/integration: uses MMIO register writes, OF match data to supply default config, runtime PM, and `of_platform_populate()` with `"simple-bus"` matching.
- Risks/study notes: only `mpr0` is initialized in the visible default config; all OPACR fields default to zero via static initialization, which may be intentional policy. Error propagation in `devm_platform_get_and_ioremap_resource()` path is flattened to `-ENOMEM` rather than `PTR_ERR`, which may hide the real probe cause.
