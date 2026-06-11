# Research: sources/bpf-next/drivers/virtio/virtio_debug.c

Source group: `group-003508-d576e472e9ef`
Grouped report: `Docs/researches/groups/group-003508-d576e472e9ef_research.md`

## `sources/bpf-next/drivers/virtio/virtio_debug.c`
- Purpose: debugfs support for inspecting device-advertised virtio features and runtime filtering of negotiated features.
- Important symbols: `virtio_debug_device_init`, `virtio_debug_device_filter_features`, `virtio_debug_device_exit`, plus per-file debugfs handlers for `device_features`, `filter_features`, and add/del/clear controls.
- Dependencies: debugfs, seq_file helpers, and the feature-bitset helpers from virtio core headers.
- Integration role: optional instrumentation layer invoked from `virtio.c`; filtering happens before feature finalization so it can emulate missing host features for testing.
- Risks: debugfs writes can intentionally perturb negotiation and driver behavior; no locking is visible around `debugfs_filter_features`, so it assumes use during setup/testing rather than concurrent renegotiation.
- Study notes: `filter_features` is subtractive via `andnot`; the interface is bit-number oriented rather than symbolic.
