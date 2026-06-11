# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_bl.c

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_bl.c`
Builds and frees QAT buffer-list descriptors from Linux scatterlists. It maps source/destination segments for DMA, supports skip offsets and optional extra destination buffers, and uses fixed in-request storage when the SG count is small.

This file is a core data-path dependency for symmetric and compression requests. Risks/study notes: `sg_virt()` assumptions mean callers need virtually addressable SG entries, DMA direction differs for in-place vs out-of-place operations, and cleanup paths are intricate because they unwind partially mapped descriptor arrays.
