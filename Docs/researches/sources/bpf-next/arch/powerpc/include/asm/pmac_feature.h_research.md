# Research: sources/bpf-next/arch/powerpc/include/asm/pmac_feature.h

Source group: `group-000815-9a6350878ba7`
Grouped report: `Docs/researches/groups/group-000815-9a6350878ba7_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/pmac_feature.h`
Purpose: PowerMac platform feature-control API plus machine-type taxonomy and low-level macio/uninorth access helpers.

Important symbols/configuration: `pmac_call_feature()` dispatches via `ppc_md.feature_call` only on `powermac`; many `PMAC_FTR_*` selectors define control points for SCC, IDE, USB, FireWire, sleep, GPIO, MPIC, etc. The header also enumerates many motherboard type IDs and flags.

Dependencies: uses `ppc_md` machine descriptor, Open Firmware `device_node`, `macio_bus`, PCI types, and raw MMIO helpers (`in_le32`, `out_be32`, etc.).

Integration role: provides the stable selector namespace and data structures that PowerMac platform code and legacy drivers use to toggle board-specific hardware functions.

Risks: header explicitly notes implementations may eventually block; `PMAC_FTR_DEF(x)` is defined after many selector macros but only as macro text substitution, so include-order inside the file is okay but easy to misread; duplicated numeric model IDs exist (`PMAC_TYPE_TITANIUM4` and `PMAC_TYPE_EMAC` both `0x50`), implying IDs are not globally unique across families.

Study notes: `macio_chip` and `uninorth_*` portions are arch-internal, not general driver API; endian differences are encoded in separate `MACIO_*` vs `UN_*` accessor families.
