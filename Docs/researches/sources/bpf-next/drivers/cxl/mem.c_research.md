# Research: sources/bpf-next/drivers/cxl/mem.c

Source group: `group-001255-11d0423a878a`
Grouped report: `Docs/researches/groups/group-001255-11d0423a878a_research.md`

## `sources/bpf-next/drivers/cxl/mem.c`
- CXL bus driver for memory expander devices on the CXL bus, not the PCI transport. It finalizes topology attachment, creates debugfs and sysfs hooks, and optionally instantiates PMEM/NVDIMM support.
- Important symbols: `cxl_mem_probe()`, debugfs handlers for DPA and poison injection/clear, `trigger_poison_list` sysfs attribute, and `cxl_mem_visible()` for feature-gated attribute exposure.
- Integration role: runs after PCI-side memdev creation. It enumerates ports, finds parent topology, adds endpoint ports, invokes attach callbacks, registers EDAC, and increments the global suspend blocker via `cxl_mem_active_inc()`.
- Risks / study notes: probe intentionally returns `-EBUSY` in several transient-topology cases; endpoint attachment depends on parent port driver already being bound. Debugfs poison operations are exposed only if command capability bits were enumerated correctly.
