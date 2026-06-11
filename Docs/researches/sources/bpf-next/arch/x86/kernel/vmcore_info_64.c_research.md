# Research: sources/bpf-next/arch/x86/kernel/vmcore_info_64.c

Source group: `group-000933-f331f33ce8d3`
Grouped report: `Docs/researches/groups/group-000933-f331f33ce8d3_research.md`

## `sources/bpf-next/arch/x86/kernel/vmcore_info_64.c`
Purpose: exports 64-bit x86 crash-dump metadata including paging, KASLR, and SME-related state.

- Important symbols: `arch_crash_save_vmcoreinfo()`, exported numbers/symbols `phys_base`, `init_top_pgt`, `KERNEL_IMAGE_SIZE`, `sme_mask`, and appended strings for `pgtable_l5_enabled` and `KERNELOFFSET`.
- Dependencies: `sme_me_mask`, `kaslr_offset()`, paging globals, `VMCOREINFO_*` helpers, and optional NUMA data export.
- Integration role: provides crash dump tooling enough information to reconstruct virtual/physical layout on x86-64 systems with features like 5-level paging or SME.
- Risks: appended string format is ABI-like for crash tools; changing names or semantics would break consumers.
- Study notes: this file is small but externally significant because it bridges kernel internals to postmortem tooling.
