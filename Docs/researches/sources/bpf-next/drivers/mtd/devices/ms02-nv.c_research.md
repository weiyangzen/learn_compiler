# Research: sources/bpf-next/drivers/mtd/devices/ms02-nv.c

Source group: `group-002331-01860d2023c7`
Grouped report: `Docs/researches/groups/group-002331-01860d2023c7_research.md`

## `sources/bpf-next/drivers/mtd/devices/ms02-nv.c`
- Purpose: MTD RAM-style driver for DEC MS02-NV battery-backed NVRAM modules on specific MIPS DECstation/DECsystem machines.
- Important symbols: `ms02nv_probe_one()` validates module presence via `MS02NV_MAGIC/MS02NV_ID` and derives SRAM size from `MS02NV_DIAG`; `ms02nv_init_one()` claims iomem resources, hides firmware-owned low RAM, and registers an `MTD_RAM` device; `ms02nv_init()` selects probe stride from KN02/KN03 controller state and scans candidate slot addresses.
- Dependencies: MIPS DEC platform headers (`kn02.h`, `kn03.h`, `ioasic_addrs.h`), low-level access helpers like `CKSEG1ADDR`, `phys_to_virt`, `get_dbe`, Linux resource management, and the MTD core.
- Integration role: Bridges a machine-specific NVRAM board into generic MTD so higher layers see only the user-safe RAM window, not the firmware diagnostic area.
- Risks/study notes: read/write paths are raw `memcpy()` with no bounds checks beyond MTD callers; module discovery is tightly coupled to firmware-written magic/status words; cleanup relies on a global singly linked list `root_ms02nv_mtd`, so ordering is simple but not concurrency-oriented.
