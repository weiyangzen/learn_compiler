# Research: sources/bpf-next/rust/kernel/drm/file.rs

Source group: `group-004163-ecaca76c4d3c`
Grouped report: `Docs/researches/groups/group-004163-ecaca76c4d3c_research.md`

## `sources/bpf-next/rust/kernel/drm/file.rs`
- Purpose: typed wrapper for open DRM client files and the driver hooks that create/destroy driver-private file state.
- Important symbols/config: `DriverFile` trait defines `open(&drm::Device<_>) -> Pin<KBox<Self>>`; `File<T>` wraps `struct drm_file` and exposes `inner() -> Pin<&T>` by reading `driver_priv`; `open_callback` stores `KBox::into_raw` in `driver_priv`, `postclose_callback` reconstructs and drops it.
- Dependencies: `drm`, `Opaque`, raw DRM file bindings.
- Integration role: per-open client state layer used by ioctl dispatch and GEM open/close callbacks.
- Risks/study notes: soundness depends on only opening files through the matching `DriverFile` implementation and on `postclose_callback` being the unique place that reclaims `driver_priv`; `inner()` assumes `open_callback` already initialized `driver_priv`.
