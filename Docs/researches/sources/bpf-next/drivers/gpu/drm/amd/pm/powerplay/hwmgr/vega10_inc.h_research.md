# Research: sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h

Source group: `group-001588-dcbb47527aed`
Grouped report: `Docs/researches/groups/group-001588-dcbb47527aed_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`
- **Purpose:** Aggregates Vega10 ASIC register headers needed by PM code.
- **Important symbols/configuration:** Includes default, offset, and mask headers for `THM`, `MP`, `GC`, and `NBIO` blocks: `thm_9_0_*`, `mp_9_0_*`, `gc_9_0_*`, and `nbio_6_1_*`.
- **Dependencies:** Purely compile-time; consumers expect generated register definitions to exist under `asic_reg/...`.
- **Integration role:** Simplifies source files like `vega10_baco.c` and `vega10_hwmgr.c` by providing a single include for the relevant register namespaces.
- **Risks:** Version skew is the main concern: wrong block revision headers would silently misdefine offsets/masks and break hardware programming.
- **Study notes:** This file is a register-definition umbrella, not logic. When a source references `mm...` or `...__MASK` macros, this include chain is typically where they originate.
