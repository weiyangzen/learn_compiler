# Research: sources/bpf-next/drivers/devfreq/event/Makefile

Source group: `group-001256-9a950456fd41`
Grouped report: `Docs/researches/groups/group-001256-9a950456fd41_research.md`

## `sources/bpf-next/drivers/devfreq/event/Makefile`
- Build glue for event providers: conditionally compiles `exynos-nocp.o`, `exynos-ppmu.o`, and `rockchip-dfi.o` from the Kconfig symbols above.
- Integration role: no shared library object here; provider modules plug into the generic `devfreq-event` core through exported registration APIs.
- Risk note: object list implies each backend is independently optional, so consumer drivers must tolerate probe deferral or missing providers.
