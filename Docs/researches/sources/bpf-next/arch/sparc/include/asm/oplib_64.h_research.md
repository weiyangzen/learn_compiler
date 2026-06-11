# Research: sources/bpf-next/arch/sparc/include/asm/oplib_64.h

Source group: `group-000885-f27035c29bb5`
Grouped report: `Docs/researches/groups/group-000885-f27035c29bb5_research.md`

## `sources/bpf-next/arch/sparc/include/asm/oplib_64.h`
- Purpose: sparc64 PROM library API for P1275-style firmware.
- Key symbols/config: PROM version/root/chosen globals, `prom_init()`, console/reboot/halt/power-off helpers, SMP CPU start/stop/idle hooks, sleep/wakeup, MMU mapping/TLB-load helpers, device-tree/property APIs, `prom_map/unmap`, and CIF entrypoints.
- Dependencies/integration: sits above PROM client-interface code and below platform/boot code.
- Risks/study notes: compared with sparc32, this API includes much richer MMU/power-management support; `prom_map` mode bits are a key firmware-side mapping ABI.
