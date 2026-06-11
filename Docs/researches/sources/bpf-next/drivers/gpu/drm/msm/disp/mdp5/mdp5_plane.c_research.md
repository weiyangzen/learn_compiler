# Research: sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_plane.c

Source group: `group-001717-07512fac3dca`
Grouped report: `Docs/researches/groups/group-001717-07512fac3dca_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/disp/mdp5/mdp5_plane.c`
- Purpose: DRM plane implementation for MDP5, including atomic state management, resource assignment checks, async-update fast path, and pipe register programming.
- Important symbols: plane properties install rotation/alpha/blend/zpos; `mdp5_plane_atomic_check_with_state()` computes caps, validates scaling bounds, decides dual-pipe source split, calculates SMP `blkcfg`, and reassigns pipes; `mdp5_plane_mode_set()` computes scaling, pixel extension, flips, CSC, and programs one or two SSPPs via `mdp5_hwpipe_mode_set()`; async helpers only allow position changes with existing pipe allocation.
- Dependencies: DRM plane helpers, framebuffer GEM helpers, `msm_framebuffer_*`, format metadata, pipe allocator, SMP calculator, default CSC config from `mdp_format.c`, CRTC pipeline/CTL helpers.
- Integration role: converts DRM plane state into actual MDP5 pipe programming and flush masks; it is the main consumer of pipe/SMP/global allocator state.
- Risks: pixel extension logic is intentionally simplistic and assumes single-pipe bilinear/upscale and PCMN/downscale behavior; `src_img_w/h = min(fb->width/height, src_w/h)` may hide oversized source windows rather than hard-failing here; async path is strict and falls back easily.
- Study notes: YUV formats force `SCALE` and `CSC` capability requirements even without geometric scaling; dual-pipe source split is width-halving only, with symmetric left/right programming and no asymmetric split handling.
