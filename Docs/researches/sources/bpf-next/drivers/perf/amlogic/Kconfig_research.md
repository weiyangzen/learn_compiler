# Research: sources/bpf-next/drivers/perf/amlogic/Kconfig

Source group: `group-002967-448983bcad4c`
Grouped report: `Docs/researches/groups/group-002967-448983bcad4c_research.md`

## `sources/bpf-next/drivers/perf/amlogic/Kconfig`
Purpose: Kconfig entry for the Amlogic DDR bandwidth PMU driver.

Important symbols/configuration: `config MESON_DDR_PMU` is a tristate gated by `ARCH_MESON || COMPILE_TEST`; help text describes DDR bandwidth/per-channel monitoring.

Dependencies: selected from the parent perf Kconfig via `source "drivers/perf/amlogic/Kconfig"`.

Integration role: build switch for the Amlogic PMU implementation under `drivers/perf/amlogic/`.

Risks: none in code behavior; scope is limited to feature gating.

Study notes: this symbol controls the composite object defined in the subdirectory Makefile.
