# Research: sources/bpf-next/include/uapi/linux/virtio_crypto.h

Source group: `group-003884-29fdfb6698c1`
Grouped report: `Docs/researches/groups/group-003884-29fdfb6698c1_research.md`

## `sources/bpf-next/include/uapi/linux/virtio_crypto.h`
- Purpose: large virtio crypto accelerator ABI for control-queue session management and data-queue crypto operations across cipher, hash, MAC, AEAD, and asymmetric services.
- Important symbols/configuration: service IDs/opcode composer `VIRTIO_CRYPTO_OPCODE`; control/data headers (`virtio_crypto_ctrl_header`, `virtio_crypto_op_header`); per-service session parameter structs; request envelopes `virtio_crypto_op_ctrl_req` and `virtio_crypto_op_data_req`; device config `virtio_crypto_config`; status/result codes `VIRTIO_CRYPTO_*`.
- Dependencies/integration: depends on standard virtio headers and `linux/types.h`; intended to sit directly on virtqueues, with little-endian wire fields (`__le32`, `__le64`) throughout.
- Risks/study notes: this ABI is structurally complex, with many unioned request bodies and algorithm ID namespaces; callers must match service/opcode/algo/session body correctly, and many fixed-size “padding” regions exist solely to freeze layout for binary compatibility.
