# Research: sources/bpf-next/arch/x86/include/asm/mem_encrypt.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/mem_encrypt.h`
- Purpose: x86 memory-encryption public interface, mainly AMD SME/SEV/SNP boot/runtime hooks.
- Key symbols/config: generic `mem_encrypt_init/setup_arch`; AMD-enabled globals `sme_me_mask`, `sev_status`; early encrypt/decrypt helpers; `sme_encrypt_kernel`, `sme_enable`, `sev_es_init_vc_handling`; `__sme_pa()` / `__sme_pa_nodebug()`.
- Dependencies/integration: used by boot code, page-table/CR3 code, and confidential-computing setup. Most functionality compiles to stubs without `CONFIG_AMD_MEM_ENCRYPT`.
- Risks: address macros intentionally propagate the encryption mask into physical addresses used for CR3/PGD handling; misuse can break page-table interpretation.
- Study notes: the most important contract is that encrypted page-table roots are represented by OR-ing `sme_me_mask` into physical addresses.
