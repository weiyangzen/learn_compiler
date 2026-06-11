# Research: sources/bpf-next/drivers/net/ethernet/sun/Kconfig

Source group: `group-002657-75d50c53d59c`
Grouped report: `Docs/researches/groups/group-002657-75d50c53d59c_research.md`

## `sources/bpf-next/drivers/net/ethernet/sun/Kconfig`
- Purpose: Kconfig menu for Sun Ethernet drivers under `drivers/net/ethernet/sun`.
- Important symbols/configuration: top-level `NET_VENDOR_SUN` gate plus per-driver tristates like `HAPPYMEAL`, `SUNBMAC`, `SUNQE`, `SUNGEM`, `CASSINI`, `SUNVNET[_COMMON]`, `LDMVSW`, and `NIU`.
- Dependencies: architecture/bus constraints are encoded directly (`SUN3`, `SBUS`, `PCI`, `SUN_LDOMS`, `INET`), and some drivers `select CRC32` or `select SUNGEM_PHY`.
- Integration role: determines which objects in the sibling `Makefile` are built, and whether they are built-in or modules.
- Risks/study notes: this is straightforward configuration metadata; the only notable behavior is that `NET_VENDOR_SUN` is a menu gate and does not itself build code.
