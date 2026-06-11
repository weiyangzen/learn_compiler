# Research: sources/bpf-next/drivers/media/platform/nxp/Makefile

Source group: `group-002192-356d584e3a95`
Grouped report: `Docs/researches/groups/group-002192-356d584e3a95_research.md`

## `sources/bpf-next/drivers/media/platform/nxp/Makefile`
- **Purpose:** Build manifest for NXP media platform drivers.
- **Important symbols/config:** Always descends into `dw100/`, `imx-jpeg/`, and `imx8-isi/` via `obj-y`; conditionally builds standalone objects for CSI bridges and mem2mem engines keyed off the Kconfig symbols.
- **Dependencies:** Tied directly to the symbols defined in the parent `Kconfig`.
- **Integration role:** Controls whether drivers are linked from subdirectories or single translation units.
- **Risks:** `obj-y += dw100/` and `obj-y += imx-jpeg/` mean the subdirectories are always visited, with actual object selection deferred to their local Makefiles.
- **Study notes:** This confirms `dw100` and `imx-jpeg` each build as a single module/object aggregate from their subtree-local Makefiles.
