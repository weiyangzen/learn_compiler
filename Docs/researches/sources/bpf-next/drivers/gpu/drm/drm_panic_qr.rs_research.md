# Research: sources/bpf-next/drivers/gpu/drm/drm_panic_qr.rs

Source group: `group-001635-e8169a3f28e8`
Grouped report: `Docs/researches/groups/group-001635-e8169a3f28e8_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_panic_qr.rs`
- Purpose: allocation-free Rust QR encoder used by DRM panic to encode compressed panic data or raw kmsg into a QR image.
- Important symbols: `Version` and `VPARAM` hold QR low-ECC layout data; `Segment` supports binary and numeric encoding; `EncodedMsg` performs segment packing and Reed-Solomon ECC; `QrImage` draws finder/alignment/timing/data/mask patterns; exported C ABI functions are `drm_panic_qr_generate()` and `drm_panic_qr_max_data_size()`.
- Dependencies/configuration: Rust-for-Linux kernel crate only; no heap allocation inside exported functions; ABI is C-facing via `#[export]`, taking caller-owned buffers and optional C string URL.
- Integration role: backing implementation for the QR-code panic screen path in `drm_panic.c`; supports a compact URL+numeric-data mode to avoid base64 overhead and fit more compressed log data in a version-limited QR code.
- Risks: intentionally simplified QR generation uses only low error correction and a fixed checkerboard mask, so robustness is lower than a full encoder; capacity calculations must stay aligned with QR spec tables; exported unsafe functions trust caller buffer sizes and pointer validity.
- Study notes: numeric segment encoding packs every 7 bytes into 17 decimal digits following a FIDO-style density trick; ARM32 avoids `u64 / 10` helper calls with manual reciprocal math in `div10()`.
