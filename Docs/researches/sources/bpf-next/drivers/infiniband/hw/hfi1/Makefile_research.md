# Research: sources/bpf-next/drivers/infiniband/hw/hfi1/Makefile

Source group: `group-001979-522fd320dae1`
Grouped report: `Docs/researches/groups/group-001979-522fd320dae1_research.md`

## `sources/bpf-next/drivers/infiniband/hw/hfi1/Makefile`
Purpose: build composition for the HFI1 driver module.

Important symbols/configuration:
- `obj-$(CONFIG_INFINIBAND_HFI1) += hfi1.o` builds one aggregated module.
- `hfi1-y := ...` lists a large multi-file driver, including transport code (`rc.o`, `uc.o`, `ud.o`), verbs (`verbs.o`, `verbs_txreq.o`), SDMA, firmware, MMU, netdev, and initialization/platform files.
- Conditional additions: `debugfs.o` only with `CONFIG_DEBUG_FS`; `fault.o` only when both fault-injection configs are enabled.
- Per-object flags: `CFLAGS_trace.o = -I$(src)` and optional `CFLAGS_driver.o` version macro via `MVERSION`.

Dependencies:
- Strong coupling across many translation units; this is not a small standalone verbs layer but a full hardware stack built into one module.

Integration role:
- Shows that `affinity.c` and `aspm.c` are always part of the driver when enabled, not optional subfeatures.
- The object list is useful for locating adjacent subsystems that the affinity/ASPM code interacts with (`sdma.o`, `verbs.o`, `device.o`, `intr.o`).

Risks:
- Feature behavior can differ significantly depending on `CONFIG_DEBUG_FS`, fault injection, and externally supplied `MVERSION`.
- The monolithic `hfi1.o` structure means many internal symbols are tightly integrated rather than modularized behind separate loadable units.

Study notes:
- Use the file list as a subsystem index when tracing call paths.
- `verbs.o` and `sdma.o` are likely the main consumers of the affinity and ASPM helpers shown in this subset.
