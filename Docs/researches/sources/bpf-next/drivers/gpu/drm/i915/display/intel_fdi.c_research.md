# Research: sources/bpf-next/drivers/gpu/drm/i915/display/intel_fdi.c

Source group: `group-001661-27d773084ea1`
Grouped report: `Docs/researches/groups/group-001661-27d773084ea1_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_fdi.c`
FDI transport control for pre-DDI and hybrid platforms: link training, PLL enable/disable, bandwidth/lane computation, affected-CRTC propagation, and state assertions. Important symbols: assert helpers, `intel_fdi_link_train()`, `ilk_fdi_compute_config()`, `intel_fdi_atomic_check_link()`, per-platform trainers (`ilk`, `gen6`, `ivb`, `hsw`), and IVB bifurcation logic for shared B/C lanes. Dependencies/integration: tied to atomic CRTC state, DP M/N computation, link-BW fallback logic, DDI buffer setup on HSW+, and MMIO register programming; main risks are platform/stepping-specific training sequences, precise udelay/posting-read timing, and IVB 3-pipe lane-sharing corner cases.
