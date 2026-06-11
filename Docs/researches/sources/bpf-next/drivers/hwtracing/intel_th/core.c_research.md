# Research: sources/bpf-next/drivers/hwtracing/intel_th/core.c

Source group: `group-001905-7bff07b6628d`
Grouped report: `Docs/researches/groups/group-001905-7bff07b6628d_research.md`

## `sources/bpf-next/drivers/hwtracing/intel_th/core.c`
- Core Intel Trace Hub bus/controller layer. Defines `intel_th_bus`, device matching/probe/remove, subdevice enumeration, character-device front door for output nodes, IRQ fanout, and exported lifecycle helpers like `intel_th_alloc()`, `intel_th_free()`, `intel_th_trace_*()`, and `intel_th_set_output()`.
- Important symbols: global `host_mode` module param; `intel_th_subdevices[]` manifest for GTH/MSC/STH/PTI/LPP/DCIH; `intel_th_output_enable()` dynamically instantiates output children; `intel_th_output_activate()/deactivate()` wrap runtime PM, module refs, and controller callbacks.
- Dependencies/integration: depends on `intel_th.h` contracts and per-subdriver callbacks (`assign`, `prepare`, `enable`, `disable`, `activate`, `fops`); PCI/platform frontends call `intel_th_alloc()`, while GTH/MSC/PTI/STH drivers register on the private `intel_th` bus.
- Risks/study notes: removal path mutates `th->thdev[]` in-place and assumes careful ordering around hub/output teardown; probe/remove rely on `-EPROBE_DEFER` until hub driver is bound; runtime-PM state juggling is subtle and worth tracing alongside output assignment rules (`GTH_NONE` counts as assigned).
