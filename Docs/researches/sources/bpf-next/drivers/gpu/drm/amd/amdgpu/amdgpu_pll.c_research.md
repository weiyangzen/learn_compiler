# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_pll.c

Source group: `group-001327-334fdad0dfeb`
Grouped report: `Docs/researches/groups/group-001327-334fdad0dfeb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_pll.c`
- Purpose: computes display PLL divider settings and selects shareable PPLLs across CRTCs.
- Important symbols: `amdgpu_pll_compute()` is the main algorithm; helpers `amdgpu_pll_reduce_ratio()` and `amdgpu_pll_get_fb_ref_div()` normalize target ratios and clamp feedback/reference dividers. `amdgpu_pll_get_use_mask()`, `amdgpu_pll_get_shared_dp_ppll()`, and `amdgpu_pll_get_shared_nondp_ppll()` inspect live CRTC usage.
- Configuration/logic: behavior is controlled by `struct amdgpu_pll` flags such as `AMDGPU_PLL_USE_FRAC_FB_DIV`, `USE_REF_DIV`, `USE_POST_DIV`, `IS_LCD`, and `PREFER_MINM_OVER_MAXP`. SI-family hardware gets a stricter `ref_div_max` rule.
- Dependencies: DRM CRTC list iteration, AtomBIOS encoder mode queries, divider utilities (`DIV_ROUND_*`, `gcd`, `clamp`, `abs`).
- Integration role: supports mode-setting / encoder programming by converting requested dot clocks into hardware dividers and by reusing PLLs when DP or matching non-DP timings allow it.
- Risks: divider arithmetic is integer-only and flag-sensitive; incorrect bounds or unit assumptions would produce unstable clocks. Non-DP sharing requires exact clock/spread-spectrum matches and connector checks.
- Study notes: `freq` handling changes when fractional feedback is enabled (`freq` vs `freq / 10`), so unit tracking matters when reading logs and divider outputs.
