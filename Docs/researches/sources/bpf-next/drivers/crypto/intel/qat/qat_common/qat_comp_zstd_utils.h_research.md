# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_comp_zstd_utils.h

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_comp_zstd_utils.h`
Header for the LZ4S-to-ZSTD conversion helper. It exports `qat_alg_dec_lz4s` and the literal-copy chunk size constant used by the implementation and callers.

Integration role is narrow but important for the ZSTD hybrid path in `qat_comp_algs.c`. Study note: it includes `linux/zstd_lib.h`, so the helper is coupled to kernel ZSTD sequence APIs rather than a QAT-local abstraction.
