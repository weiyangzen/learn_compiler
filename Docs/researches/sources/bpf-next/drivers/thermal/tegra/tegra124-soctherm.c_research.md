# Research: sources/bpf-next/drivers/thermal/tegra/tegra124-soctherm.c

Source group: `group-003367-327d3fb67327`
Grouped report: `Docs/researches/groups/group-003367-327d3fb67327_research.md`

## `sources/bpf-next/drivers/thermal/tegra/tegra124-soctherm.c`
- Purpose: Tegra124 flavor of the soctherm data tables.
- Important symbols/config: `tegra124_tsensor_config` differs from Tegra114 mainly in sampling values and `pdiv`; exported `tegra124_soctherm` sets `use_ccroc = false`, threshold grain `1000`, `bptt = 8`.
- Dependencies: `dt-bindings/thermal/tegra124-soctherm.h` and `"soctherm.h"`.
- Integration role: defines per-sensor base offsets, fuse calibration parameters, thermtrip masks, and fuse extraction rules (`FUSE_TSENSOR_COMMON`, `fuse_spare_realignment = 0x1fc`) for the shared Tegra soctherm implementation.
- Risks: comments say mask/shift bits are described elsewhere, so this file is only trustworthy when kept synchronized with the generic fuse-decoding code; all correctness hinges on static tables.
- Study notes: this is a good baseline table for later SoCs; Tegra132 reuses its dt-binding IDs, and Tegra210 keeps much of the same structure with wider thresholds.
