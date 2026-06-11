# Research: sources/bpf-next/include/dt-bindings/clock/samsung,exynos990.h

Source group: `group-003728-5c475446371a`
Grouped report: `Docs/researches/groups/group-003728-5c475446371a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/samsung,exynos990.h`
Exynos990 uses the same CMU-per-domain approach with `TOP`, `HSI0`, `PERIC0`, `PERIC1`, and `PERIS` sections. Important symbols again follow `MOUT`/`DOUT`/`GOUT` naming and many `IPCLK`/`PCLK` consumer endpoints; the main risk is mixing provider-local numbering between domains that have similar peripheral names.
