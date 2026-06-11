# Research: sources/bpf-next/arch/x86/coco/sev/core.c

Source group: `group-000902-6c4431f823ac`
Grouped report: `Docs/researches/groups/group-000902-6c4431f823ac_research.md`

## `sources/bpf-next/arch/x86/coco/sev/core.c`
Purpose: main x86 SEV/SEV-ES/SEV-SNP guest runtime, spanning early GHCB setup, SNP page-state transitions, AP bring-up/teardown, platform-device registration, sysfs exposure, SNP guest messaging, and Secure TSC initialization.

Important symbols/configuration: global negotiated state (`sev_hv_features`, `sev_secrets_pa`, `ghcb_version`, `snp_vmpl`, Secure TSC fields), per-CPU storage (`runtime_data`, `sev_vmsa`), page conversion path (`set_pages_state()`, `snp_set_memory_shared/private()`, `snp_accept_memory()`), AP/VMSA management (`wakeup_cpu_via_vmgexit()`, `snp_set_vmsa()`), GHCB lifecycle (`setup_ghcb()`, `sev_es_init_vc_handling()`), guest request crypto/messaging (`snp_msg_*()`, `snp_send_guest_request()`), and kexec cleanup (`snp_kexec_begin()/finish()`).

Dependencies: GHCB/SVM/SNP/SVSM helpers from `asm/sev.h`, `internal.h`, `vc-shared.c`, `svsm.c`; x86 paging helpers; mem encryption APIs (`set_memory_*`, `early_set_memory_decrypted`); platform core; AES-GCM helper API from `<crypto/gcm.h>`.

Integration role: this is the policy and orchestration layer for AMD confidential guest execution. It bridges low-level GHCB/SVSM protocols to kernel services like CPU startup, EFI mapping, sysfs, guest request drivers (`sev-guest`, `tpm-svsm`), and memory sharing semantics used by generic x86 encrypted-memory hooks.

Risks: many paths assume IRQ discipline and GHCB availability; failures typically terminate the guest. Page-state conversion ordering is subtle (`pvalidate` before/after shared/private transitions), VMSA cleanup leaks pages on failure, and message-sequence handling intentionally disables VMPCK on ambiguous failures to avoid AES-GCM IV reuse.

Study notes: trace boot flow through `setup_ghcb()` -> `sev_es_init_vc_handling()` -> `snp_secure_tsc_*()` and runtime conversion flow through `set_pages_state()` -> `vmgexit_psc()` -> `pvalidate_pages()`. For attestation/messaging, the key logic is `snp_msg_alloc/init()` + `snp_send_guest_request()` + `verify_and_dec_payload()`.
