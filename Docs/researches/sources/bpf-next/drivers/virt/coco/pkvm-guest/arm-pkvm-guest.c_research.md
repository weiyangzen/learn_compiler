# Research: sources/bpf-next/drivers/virt/coco/pkvm-guest/arm-pkvm-guest.c

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/coco/pkvm-guest/arm-pkvm-guest.c`
- Purpose: initializes pKVM guest hypervisor services: memory share/unshare hooks and optional MMIO guard hook.
- Important symbols: `pkvm_granule`, `arm_smccc_do_one_page()`, `pkvm_set_memory_encrypted/decrypted()`, `mmio_guard_ioremap_hook()`, `pkvm_init_hyp_services()`.
- Dependencies/integration: depends on ARM SMCCC vendor hypercalls, `arm64_mem_crypt_ops_register()`, and `arm64_ioremap_prot_hook_register()`.
- Risks: hypercall failures in MMIO guard path are only `WARN_ON_ONCE`; service enablement is all-or-nothing based on availability checks; memory share/unshare walks by page and then by sub-page granule.
- Study notes: “encrypted” here maps to unshare/share hypercalls, so read semantics through `mem_encrypt` naming rather than generic crypto meaning.
