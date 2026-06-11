# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_transport.h

Source group: `group-001243-63e9f228e375`
Grouped report: `Docs/researches/groups/group-001243-63e9f228e375_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_transport.h`
Public API for the transport layer used by higher crypto/compression code. It exposes opaque `adf_etr_ring_data`, callback type `adf_callback_fn`, and the main operations `adf_create_ring`, `adf_ring_nearly_full`, `adf_send_message`, and `adf_remove_ring`.

Integration role is narrow but central: algorithm code only needs this header to submit firmware messages without knowing bank/ring internals. Study note: `adf_create_ring` takes `num_mgs` in the prototype while the implementation uses `num_msgs`; harmless ABI-wise in C, but a small naming inconsistency.
