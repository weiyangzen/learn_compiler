# Research: sources/bpf-next/arch/arm64/xen/hypercall.S

Source group: `group-000744-689464a260f7`
Grouped report: `Docs/researches/groups/group-000744-689464a260f7_research.md`

## `sources/bpf-next/arch/arm64/xen/hypercall.S`
- Purpose: ARM64 Xen hypercall wrapper assembly.
- Key symbols: `HYPERCALL_SIMPLE` macro emits `HYPERVISOR_*` stubs loading hypercall number into `x16` then `hvc 0xEA1`; special wrappers `HYPERVISOR_dm_op` and `privcmd_call` enable TTBR0-based user access around the hypercall.
- Dependencies/integration: relies on Xen ARM calling convention, `uaccess_ttbr0_enable/disable`, Xen hypercall number macros.
- Risks: user-pointer hypercalls are security-sensitive; TTBR0/PAN assumptions are explicitly architecture-version dependent.
- Study notes: most wrappers are trivial; `dm_op` and `privcmd_call` are the interesting exception paths.
