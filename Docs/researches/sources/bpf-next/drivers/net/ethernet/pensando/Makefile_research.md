# Research: sources/bpf-next/drivers/net/ethernet/pensando/Makefile

Source group: `group-002610-726a2bb4d93c`
Grouped report: `Docs/researches/groups/group-002610-726a2bb4d93c_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/Makefile`
Purpose: vendor-level build hook.

Important symbols/configuration: `obj-$(CONFIG_IONIC) += ionic/` delegates compilation to the `ionic` subdirectory when the Kconfig symbol is enabled.

Dependencies: standard kernel kbuild.

Integration role: minimal bridge between vendor Kconfig and the actual driver objects.

Risks: none visible beyond normal kbuild coupling.

Study notes: this file confirms `IONIC` is the only driver in this vendor subtree within the provided subset.
