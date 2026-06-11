# Research: sources/bpf-next/drivers/counter/intel-qep.c

Source group: `group-001214-7c34821f61e1`
Grouped report: `Docs/researches/groups/group-001214-7c34821f61e1_research.md`

## `sources/bpf-next/drivers/counter/intel-qep.c`
Purpose: PCI Counter driver for Intel Quadrature Encoder Peripheral hardware with runtime PM and suspend/resume context save. Key symbols are register bit definitions, `intel_qep_init()`, count/ceiling/enable/spike-filter/preset-enable callbacks, static signal/synapse/count descriptors, and PM hooks that restore disabled-only writable bits carefully. Dependencies include PCI managed mapping, runtime PM, Counter core, and hardware register semantics around `QEPCON`. Integration role: exposes one quadrature count with three signals (A/B/Index) and several configurable count extensions. Risks/study notes: multiple setters reject changes while enabled (`-EBUSY`), runtime PM reference handling is part of the enable path, and `spike_filter_ns_write()` translates nanoseconds to hardware counts with non-obvious `+2` encoding.
