# Research: sources/bpf-next/arch/powerpc/kexec/vmcore_info.c

Source group: `group-000827-210c00e4079b`
Grouped report: `Docs/researches/groups/group-000827-210c00e4079b_research.md`

## `sources/bpf-next/arch/powerpc/kexec/vmcore_info.c`
- Purpose: Exports PowerPC-specific symbols/offsets into vmcoreinfo for crash dump analysis tools.
- Important symbols/config:
  - NUMA vs non-NUMA exports: `node_data` or `contig_page_data`.
  - On PPC64 sparse vmemmap: exports `vmemmap_list`, `mmu_vmemmap_psize`, `mmu_psize_defs`, and offsets in `vmemmap_backing` / `mmu_psize_def`.
  - Always exports `cur_cpu_spec` plus offsets for `cpu_spec.cpu_features` and `.mmu_features`.
  - Appends derived values `RADIX_MMU` and `KERNELOFFSET`.
- Dependencies/integration:
  - Consumed by vmcore readers, not by runtime kexec flow.
  - Tied to compile-time memory model and PowerPC MMU mode.
- Risks:
  - Crash analysis ABI sensitivity: offset or symbol drift changes what user-space crash tools can decode.
- Study notes:
  - Short file, but important as a contract with postmortem tooling.
