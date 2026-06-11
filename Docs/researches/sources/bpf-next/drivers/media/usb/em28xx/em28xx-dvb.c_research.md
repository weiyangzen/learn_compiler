# Research: sources/bpf-next/drivers/media/usb/em28xx/em28xx-dvb.c

Source group: `group-002254-f496231d44ea`
Grouped report: `Docs/researches/groups/group-002254-f496231d44ea_research.md`

## `sources/bpf-next/drivers/media/usb/em28xx/em28xx-dvb.c`
- Purpose: DVB extension for `em28xx`; owns frontend attachment, TS USB streaming, demux/dmxdev registration, suspend/resume, and board-specific digital bring-up.
- Important symbols: `struct em28xx_dvb`; `em28xx_start_streaming()` / `em28xx_stop_streaming()`; feed refcounting in `em28xx_start_feed()` / `em28xx_stop_feed()`; `em28xx_register_dvb()`; giant `em28xx_dvb_init()` switch over `dev->model`; many static demod/tuner config structs and GPIO/I2C init scripts.
- Dependencies/integration: sits on `em28xx` core USB/I2C helpers from [em28xx.h](sources/bpf-next/drivers/media/usb/em28xx/em28xx.h), Linux DVB core (`dvb_register_adapter`, `dvb_dmx_init`, `dvb_net_init`), and many external demod/tuner modules probed via `dvb_attach()` or `dvb_module_probe()`. It also bridges some hybrid boards back to analog via `dev->em28xx_set_analog_freq`.
- Risks/study notes: board support is largely table/script driven and highly stateful; several paths manually override gate control, share tuner state across frontends, or depend on legacy GPIO APIs. Error unwinding is careful but complex; the main thing to study is the per-board init path in `em28xx_dvb_init()` plus how TS mode/altsetting selection interacts with `dev->board.has_dual_ts`.
