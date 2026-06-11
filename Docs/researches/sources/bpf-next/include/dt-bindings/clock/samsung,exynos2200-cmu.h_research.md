# Research: sources/bpf-next/include/dt-bindings/clock/samsung,exynos2200-cmu.h

Source group: `group-003728-5c475446371a`
Grouped report: `Docs/researches/groups/group-003728-5c475446371a_research.md`

## `sources/bpf-next/include/dt-bindings/clock/samsung,exynos2200-cmu.h`
Exynos2200 binding is split into many local CMU namespaces (`TOP`, `ALIVE`, `PERIS`, `CMGP`, `HSI0`, `PERIC*`, `UFS`, `VTS`). Most symbols are `MOUT`/`DOUT` style mux/divider IDs rather than one global clock list, so the key dependency is the correct per-domain CMU provider node; the main study note is that ordinal reuse across sections is intentional.
