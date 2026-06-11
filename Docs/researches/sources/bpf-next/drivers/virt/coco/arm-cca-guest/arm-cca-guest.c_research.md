# Research: sources/bpf-next/drivers/virt/coco/arm-cca-guest/arm-cca-guest.c

Source group: `group-003507-8592bf6147fe`
Grouped report: `Docs/researches/groups/group-003507-8592bf6147fe_research.md`

## `sources/bpf-next/drivers/virt/coco/arm-cca-guest/arm-cca-guest.c`
- Purpose: Arm CCA/Realm guest TSM provider that generates attestation tokens via RSI calls to the RMM.
- Important symbols: `struct arm_cca_token_info`, `arm_cca_attestation_init()`, `arm_cca_attestation_continue()`, `arm_cca_report_new()`, `arm_cca_tsm_ops`, `arm_cca_guest_init/exit()`.
- Dependencies/integration: depends on `asm/rsi.h`, `is_realm_world()`, SMP CPU affinity via `smp_call_function_single()`, and TSM registration with `tsm_report_register()`.
- Risks: token generation must stay on a single CPU; the code captures `smp_processor_id()` and repeatedly reschedules there. `ret` is returned from `arm_cca_report_new()` even on the success path without explicit initialization after the loop, so correctness depends on earlier call results remaining zero. Buffer size comes from firmware-returned `max_size`.
- Study notes: the bounce granule page is important because the final token buffer may be non-contiguous.
