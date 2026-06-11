# Research: sources/bpf-next/arch/x86/kernel/sev_verify_cbit.S

Source group: `group-000932-e2e6afcdab61`
Grouped report: `Docs/researches/groups/group-000932-e2e6afcdab61_research.md`

## `sources/bpf-next/arch/x86/kernel/sev_verify_cbit.S`
- Purpose: boot-time SEV validation of the reported C-bit position by checking encrypted memory across a temporary CR3 switch.
- Important symbols/config: only active under `CONFIG_AMD_MEM_ENCRYPT`; reads `sme_me_mask`, `sev_status`, writes `sev_check_data`, returns new page-table pointer in `%rax`.
- Dependencies: CR3/CR4 manipulation, `RDRAND`, global-page disable via `X86_CR4_PGE`, early boot identity of `sev_check_data`.
- Integration role: executes before switching to a new long-mode page table, acting as a hard gate against booting with incorrect memory-encryption metadata.
- Risks/study notes: on failure it intentionally destroys `%rsp` and halts forever to block progress/ROP; correctness depends on both page tables mapping the checked location consistently except for encryption semantics.
