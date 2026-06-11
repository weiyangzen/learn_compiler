# Research: sources/bpf-next/include/linux/memory/ti-aemif.h

Source group: `group-003772-ef13a84daf67`
Grouped report: `Docs/researches/groups/group-003772-ef13a84daf67_research.md`

## `sources/bpf-next/include/linux/memory/ti-aemif.h`
Small TI AEMIF timing API header. It defines `struct aemif_cs_timings` in cycles-minus-one units and exposes `aemif_set_cs_timings()` plus validation via `aemif_check_cs_timings()`.
Integration role is external-memory-interface configuration for drivers/board code using an `aemif_device`. Risk is hardware-facing: units are encoded as “clock cycles - 1”, so off-by-one programming mistakes are easy if callers treat them as raw cycle counts.
