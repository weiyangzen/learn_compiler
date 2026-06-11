# Research: sources/bpf-next/arch/arm/mach-at91/sam_secure.c

Source group: `group-000697-9f2083da78ed`
Grouped report: `Docs/researches/groups/group-000697-9f2083da78ed_research.md`

## `sources/bpf-next/arch/arm/mach-at91/sam_secure.c`
- Purpose and role: minimal secure-world/OP-TEE detection and SMC wrapper for AT91 secure PM flows.
- Key symbols/config: `sam_smccc_call()`, `sam_linux_is_optee_available()`, `sam_secure_init()`, and `SAM_SIP_SMC_STD_CALL_VAL()`.
- Dependencies, risks, study notes: depends only on DT presence of `/firmware/optee`, not on the OP-TEE Linux driver. That keeps it lightweight but means availability is inferred from firmware node exposure; failed detection disables secure PM paths.
