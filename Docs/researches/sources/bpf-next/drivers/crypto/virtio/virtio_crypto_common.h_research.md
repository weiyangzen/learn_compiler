# Research: sources/bpf-next/drivers/crypto/virtio/virtio_crypto_common.h

Source group: `group-001252-41a727f607c9`
Grouped report: `Docs/researches/groups/group-001252-41a727f607c9_research.md`

## `sources/bpf-next/drivers/crypto/virtio/virtio_crypto_common.h`
Defines the common virtio-crypto in-kernel ABI: `struct virtio_crypto`, `struct data_queue`, control/data request wrappers, callback type, device-manager APIs, algorithm registration hooks, and the synchronous control-queue request helper prototype. This header is the integration point between the transport/core code and the per-algorithm files, especially via `virtio_crypto_request`, embedded `crypto_engine`, and device capability bitfields mirrored from the virtio config space. Study note: ownership is manual and split across files, so request cleanup correctness depends on each algorithm freeing its own extra buffers before calling `virtcrypto_clear_request()`.
