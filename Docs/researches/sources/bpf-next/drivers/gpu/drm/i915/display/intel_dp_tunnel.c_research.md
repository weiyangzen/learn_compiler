# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_tunnel.c

Source group: `group-001658-66e15b8b3ed4`
Grouped report: `Docs/researches/groups/group-001658-66e15b8b3ed4_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_dp_tunnel.c`
- Purpose: manages DP tunnel detection and bandwidth-allocation-mode integration, including inherited state handling across atomic commits and resume/suspend flows.
- Important symbols/config:
  - Tunnel lifecycle: `intel_dp_tunnel_detect()`, `disconnect()`, `destroy()`, `suspend()`, `resume()`.
  - Atomic BW bookkeeping: `intel_dp_tunnel_atomic_compute_stream_bw()`, `clear_stream_bw()`, `check_state()`, `check_link()`, `alloc_bw()`, inherited-state cleanup.
  - Manager init/cleanup: `intel_dp_tunnel_mgr_init()` / `cleanup()`.
  - Internal `intel_dp_tunnel_inherited_state` stores tunnel refs per pipe.
- Dependencies:
  - DRM DP tunnel manager/state APIs, Intel atomic state, link-training helpers for max link parameters, bandwidth-reduction helpers, active-pipe discovery.
- Integration role:
  - Extends DP connector handling when a tunnel device sits between source and sink and supports explicit bandwidth allocation.
  - Couples tunnel-required bandwidth to per-CRTC atomic state and global fallback logic.
  - Recomputes sink caps when tunnel state changes materially.
- Risks:
  - Tunnel state is split between live tunnel object, per-CRTC refs, and “inherited” state for already-active pipes; lifecycle bugs here would leak refs or leave stale BW allocations.
  - Resume path intentionally does a dummy DPRX cap read without replacing cached caps; ordering errors could desync tunnel manager vs sink state.
  - Atomic BW allocation decreases old BW first, then increases new BW; failures on increase queue retry work rather than guaranteeing immediate success.
- Study notes:
  - Start with `intel_dp_tunnel_detect()` and `intel_dp_tunnel_atomic_compute_stream_bw()` to see runtime vs atomic responsibilities.
  - This file is mostly control-plane logic around DRM tunnel APIs rather than raw DP transport.
