# Research: sources/bpf-next/drivers/gpio/gpio-clps711x.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-clps711x.c`
Very small CLPS711X GPIO platform driver that instantiates a `gpio_generic_chip` from two MMIO resources (`data`, `dir`). Behavior is selected by the OF alias id: port D inverts direction semantics and port E exposes only 3 lines; match is `cirrus,ep7209-gpio`. Risks/study: the probe hard-depends on alias numbering `gpio0`..`gpio4`, so DT alias layout is part of the ABI, and there is no IRQ handling here.
