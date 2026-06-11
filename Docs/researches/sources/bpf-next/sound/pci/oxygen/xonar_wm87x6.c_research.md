# Research: sources/bpf-next/sound/pci/oxygen/xonar_wm87x6.c

Source group: `group-004255-d0b249dc6758`
Grouped report: `Docs/researches/groups/group-004255-d0b249dc6758_research.md`

## `sources/bpf-next/sound/pci/oxygen/xonar_wm87x6.c`
- Purpose: board-specific Oxygen/CMI8788 driver glue for Xonar DS/DSX and Xonar HDAV1.3 Slim, covering WM8776/WM8766 codec programming, GPIO routing, jack detection, ALSA mixer controls, suspend/resume, and model selection.
- Important symbols:
  - `struct xonar_wm87x6`: per-card cached codec register state, jack object, HDMI state, and control pointers used for notification/inactive-state toggling.
  - `wm8776_write*` / `wm8766_write*`: bus-specific register writes plus software cache maintenance; SPI is used on DS, I2C on Slim.
  - `xonar_ds_init`, `xonar_hdav_slim_init`, cleanup/suspend/resume hooks: model lifecycle entry points wired into `oxygen_model`.
  - `ds_controls`, `hdav_slim_controls`, `lc_controls`: ALSA control tables for headphone/input/ADC filter and limiter/ALC features.
  - `model_xonar_ds`, `model_xonar_hdav_slim`, `get_xonar_wm87x6_model()`: exported model descriptors and PCI subdevice dispatch.
- Dependencies/integration:
  - Relies on Oxygen core services from `xonar.h` and chip I/O helpers such as `oxygen_write_spi`, `oxygen_write_i2c`, GPIO accessors, and `xonar_hdmi_*`.
  - Uses codec register definitions from `wm8776.h` and `wm8766.h`.
  - Integrates with ALSA mixer/jack/info infrastructure via `snd_ctl_*`, `snd_jack_*`, `snd_component_add`.
- Risks:
  - `set_wm87x6_dac_params()` is empty, so playback hw_params do not tune codec rate/format beyond fixed model defaults.
  - `update_wm8776_volume()` compares the right-channel target against `WM8776_DACLVOL` in one branch; that looks asymmetric and worth verifying as a typo or intentional cache/layout assumption.
  - Many controls encode behavior in `private_value` bitfields; maintenance is brittle without careful field mapping.
  - DS jack handling mutates GPIO routing and WM8766 mute state under GPIO interrupt flow; regressions here affect auto-speaker/headphone switching.
- Study notes:
  - The file uses software register shadows aggressively to avoid redundant bus writes and to reconstruct device state after suspend.
  - Limiter/ALC controls are dynamically activated/inactivated based on `WM8776_ALCCTRL1/2`, not merely hidden in userspace.
  - DS is the more complex variant: dual codecs, GPIO jack detect, and center/LFE remix support through WM8766 phase-routing fields.
