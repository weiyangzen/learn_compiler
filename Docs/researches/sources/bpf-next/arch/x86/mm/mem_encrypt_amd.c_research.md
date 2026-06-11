# Research: sources/bpf-next/arch/x86/mm/mem_encrypt_amd.c

Source group: `group-000949-c05c2368a0db`
Grouped report: `Docs/researches/groups/group-000949-c05c2368a0db_research.md`

## `sources/bpf-next/arch/x86/mm/mem_encrypt_amd.c`
- Purpose: AMD SME/SEV/SEV-SNP implementation for early in-place encryption/decryption, C-bit page-table changes, SNP RMP coordination, and platform policy overrides.
- Important symbols/config: early globals `sme_me_mask`, `sev_status`; early copy engine `__sme_early_enc_dec()` with SNP-aware `snp_memcpy()`; bootdata map/unmap helpers; page-level conversion helpers `prepare_pte_enc()`, `set_pte_enc_mask()`, `early_set_memory_{encrypted,decrypted}()`; and `sme_early_init()` platform hook installation.
- Dependencies/integration/risks/study notes: tightly integrates with early remap routines from `ioremap.c`, page-table walkers from `init_64.c`, SNP shared/private state transitions, hypervisor encryption-status notifications, and boot CPU/platform init hooks. Highest-risk logic is ordering: cache flushes, in-place copy, page-table C-bit changes, TLB flushes, and SNP RMP transitions must remain consistent.
