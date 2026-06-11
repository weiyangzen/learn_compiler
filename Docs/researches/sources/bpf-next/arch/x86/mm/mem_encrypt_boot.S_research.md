# Research: sources/bpf-next/arch/x86/mm/mem_encrypt_boot.S

Source group: `group-000949-c05c2368a0db`
Grouped report: `Docs/researches/groups/group-000949-c05c2368a0db_research.md`

## `sources/bpf-next/arch/x86/mm/mem_encrypt_boot.S`
- Purpose: position-independent assembly routine used to encrypt kernel memory in place from a temporary unencrypted work area during very early boot.
- Important symbols/config: `__pi_sme_encrypt_execute` sets up a scratch stack, copies the helper routine into the work area, and calls `__enc_copy`; `__enc_copy` switches to supplied page tables, flushes global TLB state, temporarily rewrites PAT entry 5 to WP, uses `wbinvd`, and copies in chunks up to `PMD_SIZE` through an intermediate buffer.
- Dependencies/integration/risks/study notes: this is coupled to the C-side early SME setup and assumes exact work-area layout and page-table preparation. Risks are architectural: wrong PAT restoration, wrong CR3 context, or wrong buffer sizing would corrupt the kernel while it is being transformed in place.
