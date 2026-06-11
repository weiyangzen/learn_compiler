# Research: sources/bpf-next/arch/x86/include/asm/sev-common.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/sev-common.h`
- Shared AMD SEV/SNP GHCB protocol constants and packed structs used by both guest and hypervisor, including MSR request/response encodings, PSC descriptors, termination reasons, and `sev_config`.
- Strong ABI file for confidential-computing plumbing. Risks: bit encodings and packed layouts must match GHCB/SNP specs exactly; comments around PSC count vs stack usage are important operational constraints.
