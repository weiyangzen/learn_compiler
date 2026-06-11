# Research: sources/bpf-next/drivers/staging/vme_user/vme_tsi148.c

Source group: `group-003352-6cc6240bd3ad`
Grouped report: `Docs/researches/groups/group-003352-6cc6240bd3ad_research.md`

## `sources/bpf-next/drivers/staging/vme_user/vme_tsi148.c`
- Real PCI bridge driver for the Tundra/Tempe TSI148: handles PCI probe/remove, register programming, master/slave window setup, DMA linked lists, location monitors, CR/CSR setup, and IRQ/error dispatch.
- Important symbols/config: `tsi148_probe/remove`, `tsi148_irqhandler` plus subhandlers, `tsi148_master_set/get/read/write/rmw`, `tsi148_slave_set/get`, DMA helpers (`tsi148_dma_list_add/exec/empty`), LM helpers, `err_chk` and `geoid` module params. The code translates generic VME flags into register fields defined in `vme_tsi148.h`.
- Dependencies/integration: depends on PCI, MMIO, DMA APIs, `vme.c` exports, and the register/descriptor definitions in `vme_tsi148.h`; it populates a `vme_bridge` consumed by the generic framework and by `vme_user.c`. Risks/study notes: `tsi148_master_set()` takes `image->lock` and then calls resource-allocation code that may sleep, which is a serious locking smell; error-check mode allocates and uses a reserved `flush_image`, but cleanup paths do not obviously free that extra master resource; `tsi148_lm_get()` ORs into caller-provided outputs without clearing them first, so callers relying on zero-init matter.
