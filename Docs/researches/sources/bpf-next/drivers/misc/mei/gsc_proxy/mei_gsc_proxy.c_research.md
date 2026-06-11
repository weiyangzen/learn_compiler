# Research: sources/bpf-next/drivers/misc/mei/gsc_proxy/mei_gsc_proxy.c

Source group: `group-002306-21150615134c`
Grouped report: `Docs/researches/groups/group-002306-21150615134c_research.md`

## `sources/bpf-next/drivers/misc/mei/gsc_proxy/mei_gsc_proxy.c`
- Purpose: MEI client driver that exposes GSC proxy messaging to i915 through the Linux component framework.
- Important symbols/config: thin send/recv wrappers `mei_gsc_proxy_send/recv`; component master bind/unbind ops; match helper `mei_gsc_proxy_component_match()`; MEI UUID table with `MEI_UUID_GSC_PROXY`.
- Dependencies: MEI client bus (`mei_cldev_*`), DRM/i915 component headers, PCI device inspection for built-in Intel VGA matching.
- Integration role: binds a matched MEI firmware client to an i915-side component, giving graphics code a transport to proxy messages through ME firmware.
- Risks: matching is intentionally limited to built-in GPU on bus 0, so discrete or differently enumerated devices are excluded; component setup occurs only after `mei_cldev_enable()`, and failure paths must unwind both component and MEI state.
- Study notes: this driver acts as a component master from the MEI side; it stores an `i915_gsc_proxy_component` in `drvdata` and hands out ops rather than processing protocol payloads itself.
