# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_asym_algs.c

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/qat_asym_algs.c`
Implements QAT-backed asymmetric algorithms for the Linux crypto API: RSA (`akcipher`) and DH (`kpp`). It encodes QAT PKE requests, allocates/alines/maps input/output buffers, chooses firmware function IDs by modulus size, handles software fallback for unsupported DH parameter sizes, and completes requests from `qat_alg_asym_callback`.

Important areas are RSA key material DMA ownership in `qat_rsa_ctx`, CRT-mode setup in `qat_rsa_setkey_crt`, DH function-ID selection, and request buffer alignment/copying for non-contiguous scatterlists. Risks/study notes: function coverage is size-limited and hard-coded, private key components are manually zeroed/freed, and correctness hinges on exact padding/left-alignment into modulus-sized buffers.
