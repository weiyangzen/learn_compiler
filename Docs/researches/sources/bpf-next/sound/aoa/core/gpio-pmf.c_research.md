# Research: sources/bpf-next/sound/aoa/core/gpio-pmf.c

Source group: `group-004205-6618e3b7a08a`
Grouped report: `Docs/researches/groups/group-004205-6618e3b7a08a_research.md`

## `sources/bpf-next/sound/aoa/core/gpio-pmf.c`
Parallel GPIO backend using PowerMac platform functions (PMF) instead of raw feature registers. Key items are `PMF_GPIO`-generated muting methods, PMF IRQ client registration for notify callbacks, detection queries via `pmf_call_function`, and exported `pmf_gpio_methods`. Integration role matches `gpio-feature.c` but through PMF abstractions; study notes: state is still cached in `implementation_private`, and lifecycle code must unregister IRQ clients and cancel delayed work before freeing.
