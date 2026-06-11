# Research: sources/bpf-next/net/mac802154/driver-ops.h

Source group: `group-004098-ad649fb99c1d`
Grouped report: `Docs/researches/groups/group-004098-ad649fb99c1d_research.md`

## `sources/bpf-next/net/mac802154/driver-ops.h`
- Purpose: inline wrappers around `ieee802154_ops`, adding tracing, capability checks, setup sequencing, and common policy for starting/stopping hardware.
- Important symbols: `drv_xmit_async()`/`drv_xmit_sync()`; address filter setters `drv_set_pan_id()`, `drv_set_extended_addr()`, `drv_set_short_addr()`, `drv_set_pan_coord()`; mode setters `drv_set_promiscuous_mode()`, `drv_set_channel()`, `drv_set_tx_power()`, `drv_set_cca_mode()`, `drv_set_lbt_mode()`, `drv_set_cca_ed_level()`, `drv_set_csma_params()`, `drv_set_max_frame_retries()`; lifecycle helpers `drv_start()` and `drv_stop()`.
- Dependencies: `ieee802154_i.h`, trace hooks from `trace.h`, `rtnetlink.h`, hardware capability flags in `ieee802154_hw`.
- Integration role: centralizes all driver callback invocation so higher layers use a uniform contract with `might_sleep()`, tracing, and fallback/error behavior. `drv_start()` is especially important because it pre-programs filters and filtering mode before calling `ops->start()`.
- Risks: `drv_start()` embeds policy about filtering-level fallback to promiscuous/software filtering; driver-specific hardware may need different sequencing, and the file comments note this as a TODO. Wrappers often `WARN_ON` then return `-EOPNOTSUPP`, so callers must be robust.
- Study notes: treat this as the HAL shim. If behavior seems surprising in cfg/iface code, check here first because policy is often hidden in the wrapper.
