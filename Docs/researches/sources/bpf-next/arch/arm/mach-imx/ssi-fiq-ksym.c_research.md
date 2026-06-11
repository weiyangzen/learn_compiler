# Research: sources/bpf-next/arch/arm/mach-imx/ssi-fiq-ksym.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-imx/ssi-fiq-ksym.c`
- Pure export file for SSI FIQ support symbols from platform data: buffers, handler bounds, and base pointer.
- Integration role: lets loadable code reference the FIQ handler data defined in `ssi-fiq.S`.
