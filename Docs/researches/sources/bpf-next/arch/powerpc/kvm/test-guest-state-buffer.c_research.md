# Research: sources/bpf-next/arch/powerpc/kvm/test-guest-state-buffer.c

Source group: `group-000833-3d6c4ed4d6a9`
Grouped report: `Docs/researches/groups/group-000833-3d6c4ed4d6a9_research.md`

## `sources/bpf-next/arch/powerpc/kvm/test-guest-state-buffer.c`
KUnit coverage for the PowerPC KVM guest-state-buffer API: buffer allocation/reset, element encoding/iteration/parsing, bitmap handling, message ops, and one real `H_GUEST_GET_STATE` hostwide-counter path. Key symbols are `kvmppc_gsb_*`, `kvmppc_gse_*`, `kvmppc_gsp_*`, `kvmppc_gsbm_*`, and custom `kvmppc_gs_msg_ops` instances used to exercise fill/refresh contracts. Risks visible in the test itself: `test1_fill_info()` writes the process-table payload with `KVMPPC_GSID_PARTITION_TABLE`, so that path may be misidentified, and `test_gs_msg()` / `test_gs_hostwide_msg()` allocate `gsb` but never free it.
