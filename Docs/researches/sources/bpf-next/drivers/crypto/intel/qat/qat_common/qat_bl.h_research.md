# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_bl.h

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_bl.h`
Declares QAT buffer-list wire/layout structs and request buffer bookkeeping. It also provides `qat_algs_alloc_flags()` to map async-request sleepability to `GFP_KERNEL` vs `GFP_ATOMIC`.

Important symbols are `qat_alg_buf`, `qat_alg_buf_list`, `qat_alg_fixed_buf_list`, `qat_request_buffs`, and `qat_sgl_to_bufl_params`. Study note: the `static_assert` protects the packed header/layout contract, which matters because these descriptors are DMAed to hardware.
