# Research: sources/bpf-next/include/drm/drm_mode_config.h

Source group: `group-003718-f390a911594f`
Grouped report: `Docs/researches/groups/group-003718-f390a911594f_research.md`

## `sources/bpf-next/include/drm/drm_mode_config.h`
- Purpose: central KMS mode-configuration state for a DRM device, plus driver-global callbacks for framebuffer creation, mode validation, and atomic check/commit.
- Important symbols: `struct drm_mode_config_funcs` and the very large `struct drm_mode_config`. Public lifecycle is `drmm_mode_config_init()`, `drm_mode_config_reset()`, and `drm_mode_config_cleanup()`.
- Dependencies/integration: ties together modeset locks, object/tile IDRs, connector/encoder/plane/CRTC/property lists, framebuffer tracking, polling work, blob properties, and the default KMS property pointers. It is the global nexus for atomic and legacy KMS state.
- Integration role: every modesetting driver fills this structure on `struct drm_device`. Driver hooks like `fb_create`, `atomic_check`, and `atomic_commit` are effectively the top-level KMS ABI implementation points.
- Risks/study notes: the comments are almost a contract specification. Atomic hooks must separate validation from commit, avoid extra lock acquisition in commit, and preserve current display enablement semantics. The structure also carries many legacy quirks (`quirk_addfb_*`, `fb_modifiers_not_supported`) that affect user ABI and compatibility.
