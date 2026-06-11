# Research: sources/bpf-next/include/linux/container.h

Source group: `group-003750-ec59db889528`
Grouped report: `Docs/researches/groups/group-003750-ec59db889528_research.md`

## `sources/bpf-next/include/linux/container.h`
Purpose: small API for the “container” bus/device type.

- Important symbols: external `container_subsys`, `struct container_dev { struct device dev; int (*offline)(...) ; }`, and `to_container_dev()`.
- Dependencies: `<linux/device.h>` and `container_of()`.
- Integration role: lets code treat `container_dev` as a device subclass on the container bus.
- Risks: only an `offline` hook is exposed here; lifecycle, probing, and bus semantics are elsewhere.
- Study notes: very small wrapper header; the bus implementation is explicitly elsewhere (`drivers/base/power/container.c`).
