# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal-xscom.c

Source group: `group-000847-40d65bb474c9`
Grouped report: `Docs/researches/groups/group-000847-40d65bb474c9_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-xscom.c`
- Purpose: exposes raw OPAL XSCOM access per chip through debugfs.
- Important symbols/config: `opal_scom_unmangle()`, `opal_scom_read()/write()`, `scom_debug_read()/write()`, `scom_debug_init_one()`, debugfs tree `scom/<chip>/{devspec,access}`.
- Dependencies: OPAL XSCOM read/write calls, debugfs, OF chip discovery via `"scom-controller"`, `of_get_ibm_chip_id()`.
- Integration role: diagnostic/debug path for service tooling or developers to inspect SCOM registers.
- Risks: address mangling exists solely to work around debugfs offset semantics and is easy to misuse; debugfs raw access can change hardware state; return codes are flattened to `-EIO`.
- Study notes: the file interface uses 8-byte aligned offsets/counts, with file offset translated into register index.
