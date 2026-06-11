# Research: sources/bpf-next/arch/powerpc/platforms/pasemi/pci.c

Source group: `group-000844-a25e11f9a629`
Grouped report: `Docs/researches/groups/group-000844-a25e11f9a629_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pasemi/pci.c`
Purpose: PA Semi PCI host bridge implementation, including config-space access, errata workaround, Nemo SB600 scan quirk, and root bus creation.

Important symbols/configuration: `pa_pxp_ops`, `PA_PXP_CFA` address formula, offset validity rules (device 0 function 0 spans 8KB), workaround for erratum 5945 on root ports, optional `sb600_set_flag()` for Nemo, and `pas_pci_init()` / `pasemi_pci_getcfgaddr()`.

Dependencies: OF rootbus node `"pasemi,rootbus"`, ISA bridge discovery, `pasemi_pci_controller_ops`, machine config `CONFIG_PPC_PASEMI_NEMO`.

Integration role: primary PHB discovery/config backend for all PA Semi boards.

Risks: many hard-coded assumptions: config space at `0xe0000000`, root ports at slots 16/17 funcs <4, and SB600 behind bus 5. Workaround_5945 does read-modify-write on config space and may have side effects if applied too broadly.

Study notes: this file is where PA Semi diverges most from generic PCI host code; understand it before reading higher-level setup or device quirks.
