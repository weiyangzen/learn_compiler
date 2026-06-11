# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal-fadump.h

Source group: `group-000846-0371127538d5`
Grouped report: `Docs/researches/groups/group-000846-0371127538d5_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-fadump.h`
- Purpose: Shared metadata and CPU-state format definitions for OPAL fadump.
- Important symbols/config: `OPAL_FADUMP_MIN_BOOT_MEM`, `struct opal_fadump_mem_struct`, HDAT CPU data version/constants, `struct hdat_fadump_thread_hdr`, `struct hdat_fadump_reg_entry`, and helpers `opal_fadump_set_regval_regnum()` / `opal_fadump_read_regs()`.
- Dependencies/integration: bridges firmware-provided HDAT register entries into kernel `pt_regs`; uses big-endian fields and POWER SPR identifiers from `<asm/reg.h>`.
- Risks/study notes: the helper only maps a subset of SPR/architected fields into `pt_regs`; unsupported register IDs are silently ignored. This header is the schema reference for both `opal-fadump.c` and `opal-core.c`.
