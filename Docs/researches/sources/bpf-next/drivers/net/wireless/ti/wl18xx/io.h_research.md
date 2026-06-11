# Research: sources/bpf-next/drivers/net/wireless/ti/wl18xx/io.h

Source group: `group-002915-5d72391fdd46`
Grouped report: `Docs/researches/groups/group-002915-5d72391fdd46_research.md`

## `sources/bpf-next/drivers/net/wireless/ti/wl18xx/io.h`
Declares the halfword top-register access helpers with `__must_check`. Integration role is limited boot/runtime hardware register access from wl18xx-specific code. Study note: the API exposes raw integer addresses, so callers must already know the correct partition/register space.
