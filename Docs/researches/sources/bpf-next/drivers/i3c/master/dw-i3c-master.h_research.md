# Research: sources/bpf-next/drivers/i3c/master/dw-i3c-master.h

Source group: `group-001918-a52d863ee8c6`
Grouped report: `Docs/researches/groups/group-001918-a52d863ee8c6_research.md`

## `sources/bpf-next/drivers/i3c/master/dw-i3c-master.h`
- Purpose: shared declarations for the DW backend and wrappers.
- Important symbols/config: `struct dw_i3c_master` holds core state, queue state, DAT mirror, timing registers, quirk flags, and `platform_ops`; `struct dw_i3c_platform_ops` defines platform init and DAT-IBI customization hooks.
- Dependencies: clocks, reset control, `linux/i3c/master.h`.
- Integration role: exposes the reusable backend ABI used by `ast2600-i3c-master.c` and the base DW driver.
- Risks: `DW_I3C_MAX_DEVS` is fixed at 32, so wrappers must match hardware limits; comments note that `devs_lock` only protects `ibi_dev` races, not full DAT mutation.
- Study notes: this header is the compact map of what the DW common layer owns versus what platform wrappers can override.
