# Research: sources/bpf-next/drivers/gpu/drm/bridge/analogix/Makefile

Source group: `group-001613-80a06ad0f601`
Grouped report: `Docs/researches/groups/group-001613-80a06ad0f601_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/analogix/Makefile`
- Purpose: build map for Analogix bridge drivers and the shared DP core.
- Important symbols/configuration: `analogix_dp-objs := analogix_dp_core.o analogix_dp_reg.o analogix-i2c-dptx.o`; per-driver objects for `analogix-anx6345.o`, `anx7625.o`, `analogix-anx78xx.o`.
- Dependencies: Analogix Kconfig symbols.
- Integration role: shows that ANX6345 is standalone while several other drivers share `analogix_dp.o`.
- Risks: none in runtime behavior.
- Study notes: ANX6345 does not use `analogix_dp.o`; it instead includes `analogix-i2c-dptx.h`/`txcommon` helpers directly.
