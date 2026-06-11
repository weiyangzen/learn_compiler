# Research: sources/bpf-next/drivers/usb/typec/mux/wcd939x-usbss.c

Source group: `group-003462-e215f59fba29`
Grouped report: `Docs/researches/groups/group-003462-e215f59fba29_research.md`

## `sources/bpf-next/drivers/usb/typec/mux/wcd939x-usbss.c`
- **Purpose:** I2C driver for Qualcomm `wcd9390-usbss`, exposing a Type-C switch and mux that programs an external USB/DP/audio crosspoint.
- **Key symbols/config:** `struct wcd939x_usbss` stores regmap, regulator/GPIO handles, downstream codec mux/switch, and current `orientation/mode/svid`. `wcd939x_usbss_set()` is the main state machine: it decodes USB/DP/audio mode, clears prior switch state, then programs audio accessory, USB SS, and DP AUX routing registers. `wcd939x_usbss_coeff_init[]` seeds analog linearizer coefficients for audio mode.
- **Dependencies/integration:** Uses `regmap`, optional `reset` GPIO, optional `vdd` regulator, Type-C class APIs (`typec_switch_register`, `typec_mux_register`), and forwards final orientation/mux events to a codec-side mux/switch obtained from firmware (`fwnode_typec_mux_get`, `fwnode_typec_switch_get`).
- **Risks:** Large register script with many ordered side effects and timing gaps (`usleep_range`, `msleep`) is sensitive to hardware sequencing. The coefficient init loop ignores `regmap_update_bits()` return values. Mode handling supports only USB, audio, and DP Alt Mode combinations explicitly enumerated here.
- **Study notes:** Probe performs power/reset bring-up, sets manual source select, enables dynamic boosting, enables the device bit in `SWITCH_SETTINGS_ENABLE`, then initializes SAFE mode before registering Type-C endpoints.
