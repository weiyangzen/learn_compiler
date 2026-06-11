# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_comp_req.h

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_comp_req.h`
Small helper header for building compression firmware requests from prebuilt context templates and for decoding completion fields. It abstracts request copying, source/destination population, opaque tagging, and response counter/error/status extraction.

Its integration role is convenience and consistency for `qat_comp_algs.c`. Study note: decompression uses the second template slot in the context buffer (`fw_tmpl++`), so `QAT_COMP_CTX_SIZE` intentionally holds back-to-back comp/decomp request skeletons.
