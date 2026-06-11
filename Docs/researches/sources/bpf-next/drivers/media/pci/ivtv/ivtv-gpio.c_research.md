# Research: sources/bpf-next/drivers/media/pci/ivtv/ivtv-gpio.c

Source group: `group-002167-7a4fb4654f19`
Grouped report: `Docs/researches/groups/group-002167-7a4fb4654f19_research.md`

## `sources/bpf-next/drivers/media/pci/ivtv/ivtv-gpio.c`
Purpose: board-specific GPIO support, including tuner reset lines, IR reset, and a GPIO-backed V4L2 subdevice for audio/video routing and mute/stereo/sample-rate control on boards without smarter I2C-controlled audio logic.

Important symbols/configuration:
- Register offsets: `IVTV_REG_GPIO_IN/OUT/DIR`.
- `ivtv_reset_ir_gpio`: PVR-150-specific IR reset pulse.
- `ivtv_reset_tuner_gpio`: XC2028 reset callback using `card->xceive_pin`.
- GPIO-backed subdev ops:
  - `subdev_s_clock_freq` maps sample rate to `gpio_audio_freq`.
  - `subdev_g_tuner` / `subdev_s_tuner` expose stereo/lang state via GPIO detect/mode bits.
  - `subdev_s_radio`, `subdev_s_audio_routing`, `subdev_s_video_routing` switch card routing by masks/tables.
  - `subdev_s_ctrl` implements `V4L2_CID_AUDIO_MUTE`.
- `ivtv_gpio_init`: applies initial direction/output values, sets Xceive pin high, registers the GPIO subdevice and its control handler.

Dependencies/integration:
- Consumes declarative GPIO tables from `struct ivtv_card`.
- Registered during probe before I2C init; later appears as `IVTV_HW_GPIO` subdevice for generic routing calls.

Risks:
- All GPIO behavior is table-driven; bad masks or initial values can break mute, input routing, tuner reset, or sample rate.
- `subdev_s_audio_routing` and `subdev_s_video_routing` accept small numeric input enums that must match upstream callers’ conventions.
- No synchronization beyond normal driver locking around direct GPIO register writes.

Study notes:
- This file turns passive card metadata into active hardware control.
- Boards with smarter audio/video chips bypass much of this via non-GPIO subdevices.
