# Research: sources/bpf-next/drivers/media/dvb-core/dvb_frontend.c

Source group: `group-002105-8ed98f30cd48`
Grouped report: `Docs/researches/groups/group-002105-8ed98f30cd48_research.md`

## `sources/bpf-next/drivers/media/dvb-core/dvb_frontend.c`
Purpose: DVB frontend core for tuning, events, ioctl/property translation, compatibility between DVBv3 and DVBv5 APIs, and the frontend tuning thread.

Important symbols/configuration:
- Module params: `frontend_debug`, `dvb_shutdown_timeout`, `dvb_force_auto_inversion`, `dvb_override_tune_delay`, `dvb_powerdown_on_sleep`, `dvb_mfe_wait_time`.
- `struct dvb_frontend_private`: thread state, event queue, tune state, DISEqC/tone/voltage state, zigzag/autotune variables.
- Tune-state bits `FESTATE_*`; `FESTATE_WAITFORLOCK`, `FESTATE_SEARCHING_*`, `FESTATE_LOSTLOCK` are composites.
- Thread/lifecycle: `dvb_frontend_start()`, `dvb_frontend_thread()`, `dvb_frontend_stop()`, `dvb_frontend_suspend()`, `dvb_frontend_resume()`.
- Property translation: `dvbv3_type()`, `dtv_property_cache_sync()`, `dtv_property_legacy_params_sync()`, `dvbv5_set_delivery_system()`, `dvbv3_set_delivery_system()`.
- Registration: `dvb_register_frontend()`, `dvb_unregister_frontend()`, `dvb_frontend_detach()`.

Dependencies:
- Heavy dependence on frontend driver ops (`set_frontend`, `read_status`, `tune`, `search`, `get_frontend_algo`, `set_tone`, `set_voltage`, tuner ops, DISEqC ops, power-management ops).
- Device registration via `dvbdev`.
- Media controller integration under `CONFIG_MEDIA_CONTROLLER_DVB`.

Integration role:
- Sits between userspace frontend ioctls and hardware-specific frontend drivers.
- Maintains the canonical `dtv_property_cache`, converts old `FE_SET_FRONTEND`/`FE_GET_FRONTEND` API to/from DVBv5 properties, and emits event queue updates for tune/status changes.

Risks:
- Thread/semaphore/event interactions are intricate; correctness depends on `fepriv->sem`, `wait_queue`, `wakeup`, and `fe->exit` sequencing.
- DVBv3 emulation is intentionally heuristic for multi-standard devices; delivery-system fallback can surprise legacy userspace.
- `dvb_frontend_swzigzag()` mutates cached tuning parameters transiently during software search; drivers must preserve cache semantics.
- Open-path MFE sharing and TS bus control have hardware-specific timing/ownership edge cases.

Study notes:
- `dvb_frontend_handle_ioctl()` is the main control-plane switch.
- `dtv_set_frontend()` is the core “commit cached properties to tune thread” path.
- For tuning behavior, distinguish three algorithms: `DVBFE_ALGO_HW`, `DVBFE_ALGO_SW`, and `DVBFE_ALGO_CUSTOM`.
