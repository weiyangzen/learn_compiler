# Research: sources/bpf-next/drivers/gpu/drm/drm_panic.c

Source group: `group-001635-e8169a3f28e8`
Grouped report: `Docs/researches/groups/group-001635-e8169a3f28e8_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_panic.c`
- Purpose: DRM panic handler that renders a panic screen directly into a scanout buffer, optionally showing user text, kernel log text, or a QR code.
- Important symbols: scanout drawing primitives `drm_panic_blit()` / `drm_panic_fill()`, screen composers `draw_panic_screen_user()`, `draw_panic_screen_kmsg()`, QR path `draw_panic_screen_qr_code()`, registration `drm_panic_register()/unregister()`, and panic callback `drm_panic()`.
- Dependencies/configuration: relies on `get_scanout_buffer` and optional `panic_flush` plane helper callbacks, framebuffer format conversion helpers, `kmsg_dump`, `kmap_local_page_try_from_panic()`, optional logo support, optional QR support via `CONFIG_DRM_PANIC_SCREEN_QR_CODE`, and debugfs test hooks under `CONFIG_DRM_PANIC_DEBUG`.
- Integration role: attaches one `kmsg_dumper` per eligible plane and uses whichever plane can expose a writable scanout buffer during panic; supports direct mapped buffers, page arrays, or driver-provided pixel callback.
- Risks: panic-context restrictions dominate design: no sleeping, no allocation in callback, best-effort locking only via `drm_panic_trylock`; only certain single-plane pixel formats are supported; 24-bit page-backed paths have special cross-page writes that are easy to get wrong.
- Study notes: module parameter `panic_screen` selects `user`, `kmsg`, or `qr_code`; QR buffers are preallocated at init; `panic_msg`’s last line is dynamically replaced with panic description then cleared.
