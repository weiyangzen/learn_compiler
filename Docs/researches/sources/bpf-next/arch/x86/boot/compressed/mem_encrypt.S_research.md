# Research: sources/bpf-next/arch/x86/boot/compressed/mem_encrypt.S

Source group: `group-000900-30d3b435827e`
Grouped report: `Docs/researches/groups/group-000900-30d3b435827e_research.md`

## `sources/bpf-next/arch/x86/boot/compressed/mem_encrypt.S`
- Purpose: AMD SEV/SEV-ES early boot assembly support, including discovering the encryption C-bit, handling #VC for CPUID before GHCB setup, loading an early 32-bit IDT, and validating C-bit correctness.
- Important symbols/configuration: `get_sev_encryption_bit`, `sev_es_req_cpuid`, `startup32_vc_handler`, `startup32_load_idt`, `startup32_check_sev_cbit`, globals `sme_me_mask`, `sev_status`, `sev_check_data`.
- Dependencies/integration: uses CPUID, MSRs, `vmmcall`, early 32-bit IDT state, `X86_TRAP_VC`, and includes `../../kernel/sev_verify_cbit.S` for 64-bit side logic.
- Integration role: enables the compressed boot path to survive encrypted-guest startup before full SEV runtime services are available.
- Risks: hypervisor interaction is extremely delicate; malformed or malicious CPUID responses trigger guest termination/halt; paging/C-bit verification intentionally halts on mismatch.
- Study notes: the early #VC handler only supports CPUID exits and advances RIP by 2 bytes to skip the emulated instruction.
