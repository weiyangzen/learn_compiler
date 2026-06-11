# Research: sources/bpf-next/drivers/misc/mei/gsc_proxy/Kconfig

Source group: `group-002306-21150615134c`
Grouped report: `Docs/researches/groups/group-002306-21150615134c_research.md`

## `sources/bpf-next/drivers/misc/mei/gsc_proxy/Kconfig`
- Purpose: build switch for the MEI GSC Proxy client driver.
- Important symbols/config: `CONFIG_INTEL_MEI_GSC_PROXY` depends on `INTEL_MEI_ME` and graphics-related configs or `COMPILE_TEST`.
- Dependencies: requires the MEI core/ME transport and a graphics side using the i915/Xe component interface.
- Integration role: gates the client-bus driver in `gsc_proxy/`.
- Risks: runtime usefulness depends on both sides of the component match being present, not just successful build.
- Study notes: help text frames it as proxying between GSC services on the graphics card and services on CSE/ME firmware.
