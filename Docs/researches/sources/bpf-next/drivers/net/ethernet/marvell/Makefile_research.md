# Research: sources/bpf-next/drivers/net/ethernet/marvell/Makefile

Source group: `group-002526-6b3da66588ae`
Grouped report: `Docs/researches/groups/group-002526-6b3da66588ae_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/Makefile`
- Purpose: Kbuild object/subdirectory mapping for Marvell Ethernet drivers.
- Important symbols/configuration:
  - Direct object mapping for `mvmdio`, `mv643xx_eth`, `mvneta_bm`, `mvneta`, `pxa168_eth`, `skge`, `sky2`.
  - Directory builds for `mvpp2/`, `octeon_ep/`, `octeon_ep_vf/`, `octeontx2/`, `prestera/`.
- Dependencies:
  - Mirrors Kconfig symbols for conditional builds; some subdirs are unconditional `obj-y`.
- Integration role:
  - Defines compilation layout of the Marvell Ethernet subtree.
- Risks:
  - `obj-y` for several subdirectories means their internal Kbuild files must self-gate correctly.
- Study notes:
  - Pair with `marvell/Kconfig` to understand which drivers are leaf objects versus nested subsystems.
