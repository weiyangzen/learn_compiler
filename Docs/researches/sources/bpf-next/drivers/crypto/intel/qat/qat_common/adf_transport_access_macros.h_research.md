# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_transport_access_macros.h

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_transport_access_macros.h`
Defines transport/ring constants and bit/size conversion macros: ring size encodings, message size encodings, minimum allocation size, modulo encoding, ring config builders, and inflight capacity calculations. This header is effectively the transport ABI contract between software ring bookkeeping and CSR programming.

Important symbols are `ADF_SIZE_TO_RING_SIZE_IN_BYTES`, `ADF_MSG_SIZE_TO_BYTES`, `ADF_MAX_INFLIGHTS`, `BUILD_RING_CONFIG`, `BUILD_RESP_RING_CONFIG`, and `ADF_RING_EMPTY_SIG`. Risks/study notes: many formulas assume power-of-two hardware encodings; `ADF_RING_SIZE_IN_BYTES_TO_SIZE` looks suspiciously asymmetric with `ADF_SIZE_TO_RING_SIZE_IN_BYTES` and is worth verifying where used.
