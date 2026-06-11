# Research: sources/bpf-next/arch/arm/mm/proc-macros.S

Source group: `group-000715-aacd6da60bad`
Grouped report: `Docs/researches/groups/group-000715-aacd6da60bad_research.md`

## `sources/bpf-next/arch/arm/mm/proc-macros.S`
- Purpose: Shared assembly utility layer for ARM MM/proc backends.
- Key symbols/config: field-access macros (`vma_vm_mm`, `act_mm`, `mmid`, `asid`), control-value macro `crval`, cache-line-size readers, PTE translators (`armv6_set_pte_ext`, `armv3_set_pte_ext`, xscale split macros), MPU helper macros (`pr_sz`, `pr_val`), and `define_processor_functions`.
- Dependencies/integration: Included by nearly every `proc-*.S` file; it encodes the ABI of processor-function tables and the hardware-vs-Linux PTE dual-write convention.
- Risks/study notes: This is the key decoder ring for all assembly backends. The compile-time PTE layout checks show these routines depend on very specific bit assignments in `asm/pgtable.h`.
