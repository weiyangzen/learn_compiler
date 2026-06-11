# Research: sources/bpf-next/drivers/gpu/drm/drm_privacy_screen.c

Source group: `group-001636-8f58b2d95908`
Grouped report: `Docs/researches/groups/group-001636-8f58b2d95908_research.md`

## `sources/bpf-next/drivers/gpu/drm/drm_privacy_screen.c`
- Purpose: core privacy-screen provider/consumer class so non-KMS platform drivers can expose privacy-screen state and KMS drivers can consume it through standard connector properties.
- Important symbols: global lookup/device lists with `drm_privacy_screen_lookup_add/remove()` and `drm_privacy_screen_get()/put()`; state APIs `drm_privacy_screen_set_sw_state()`, `drm_privacy_screen_get_state()`; notifier APIs; provider registration via `drm_privacy_screen_register()/unregister()` plus sysfs attributes `sw_state` and `hw_state`.
- Dependencies/integration/risks: depends on `drm_class`, generic device model, notifier chains, and three public headers for machine/consumer/driver roles. Matching is fuzzy and precedence-based (`dev+con > dev > con`), so study the lookup algorithm and deferred-probe behavior (`-EPROBE_DEFER`). Risk areas are provider lifetime versus lookup list contents, correct locking around `priv->ops`, and honoring locked HW state semantics.
