# Research: sources/bpf-next/arch/x86/include/asm/processor-flags.h

Source group: `group-000916-5f472260890a`
Grouped report: `Docs/researches/groups/group-000916-5f472260890a_research.md`

## `sources/bpf-next/arch/x86/include/asm/processor-flags.h`
Defines x86 processor-flag related masks that are architecture-policy dependent, most notably `X86_VM_MASK` and CR3 layout masks (`CR3_ADDR_MASK`, `CR3_PCID_MASK`, `CR3_NOFLUSH`, PTI user PCID bit). Depends on SME encryption masking and 32-bit vs 64-bit behavior. Integration role: common constants for CR3 manipulation and flag interpretation across MM and entry code. Risk: CR3 address masking varies with PCID, PAE, SME, and LAM; using raw `PHYSICAL_PAGE_MASK` would be wrong in several modes.
