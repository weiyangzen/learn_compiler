# Research: sources/bpf-next/drivers/staging/vme_user/vme_bridge.h

Source group: `group-003352-6cc6240bd3ad`
Grouped report: `Docs/researches/groups/group-003352-6cc6240bd3ad_research.md`

## `sources/bpf-next/drivers/staging/vme_user/vme_bridge.h`
- Backend-facing bridge contract: defines per-resource internal structs, the master `struct vme_bridge`, and the function-pointer ABI that hardware-specific drivers must implement.
- Important symbols/config: `struct vme_master_resource`, `vme_slave_resource`, `vme_dma_resource`, `vme_lm_resource`, `vme_error_handler`, `vme_irq`, and the bridge ops table (`master_*`, `slave_*`, DMA list ops, IRQ ops, LM ops, slot_get, alloc/free_consistent). `VME_CRCSR_BUF_SIZE` fixes the CR/CSR shadow size at 508 KiB.
- Dependencies/integration: the generic core in `vme.c` walks these lists and dispatches through these callbacks; `vme_fake.c` and `vme_tsi148.c` instantiate/populate this structure. Risks/study notes: lock choice is part of the contract (`spinlock_t` for master windows, `mutex` elsewhere), so backend ops must respect sleep/non-sleep context; this header carries ABI-relevant layout for DMA attributes and error handling, so list ownership and callback lifetime need close review.
