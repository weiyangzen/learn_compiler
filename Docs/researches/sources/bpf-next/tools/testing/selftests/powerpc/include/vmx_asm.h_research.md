# Research: sources/bpf-next/tools/testing/selftests/powerpc/include/vmx_asm.h

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/include/vmx_asm.h`
Purpose: VMX save/restore/load helper macros and a `load_vmx` routine for test assembly. It assumes 16-byte alignment and manipulates VMX nonvolatile registers `v20`-`v31`. Integration is used by vector-state preservation tests; study note is that it is intentionally intrusive and not general-purpose ABI glue.
