# Research: sources/bpf-next/include/xen/interface/hvm/params.h

Source group: `group-003891-62dcb2fb1865`
Grouped report: `Docs/researches/groups/group-003891-62dcb2fb1865_research.md`

## `sources/bpf-next/include/xen/interface/hvm/params.h`
Purpose: enumerates `HVMOP_{set,get}_param` parameter indices and value encodings. Important symbols are `HVM_PARAM_*`, callback delivery types (`GSI`, `PCI_INTX`, and arch-dependent type `2`), timer modes `HVMPTM_*`, and `HVM_NR_PARAMS`; it depends on `hvm_op.h` and integrates with guest/toolstack configuration of HVM runtime behavior. Risks/study notes: type `2` means vector on x86 but PPI on ARM, many parameters are feature-gated elsewhere (`XENFEAT_hvm_callback_vector`), and `HVM_NR_PARAMS` makes index growth ABI-visible.
