# Research: sources/bpf-next/drivers/mtd/maps/lantiq-flash.c

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/maps/lantiq-flash.c`
- OF/platform driver for Lantiq SoC NOR flash with custom address-swizzling during CFI probe and unlock-address fixups afterward. Key pieces are `ltq_read16()`, `ltq_write16()`, `ltq_copy_from()/copy_to()`, `LTQ_NOR_PROBING` vs `LTQ_NOR_NORMAL`, and the post-probe `cfi->addr_unlock1/2 ^= 1`.
- It depends on SoC-global `ebu_lock`, OF-compatible `"lantiq,nor"`, and generic `cfi_probe`. There is a clear visible bug in probe ordering: `ltq_mtd->map->virt = ...` is executed before `ltq_mtd->map` is allocated, so the first dereference is against an uninitialized pointer.
