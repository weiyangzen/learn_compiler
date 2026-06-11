# Research: sources/bpf-next/drivers/media/dvb-frontends/rtl2832_sdr.h

Source group: `group-002120-0f3a1b48ea08`
Grouped report: `Docs/researches/groups/group-002120-0f3a1b48ea08_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/rtl2832_sdr.h`
- Purpose: platform-data contract for the RTL2832 SDR driver.
- Important symbols/config:
  - `struct rtl2832_sdr_platform_data` provides `clk`, `tuner`, shared `regmap`, DVB frontend pointer, optional tuner `v4l2_subdev`, and owning `dvb_usb_device`.
  - Tuner IDs mirror the RTL2832 demod side, except no `SI2157` entry is exposed here.
- Dependencies/integration:
  - Consumed by the platform driver in `rtl2832_sdr.c`.
  - Bridges DVB demod/tuner control into the SDR/V4L2 world.
- Risks:
  - Shared ownership is implicit: the SDR driver assumes all referenced objects remain valid until remove.
- Study notes:
  - This header defines the SDR-side dependency injection surface.
