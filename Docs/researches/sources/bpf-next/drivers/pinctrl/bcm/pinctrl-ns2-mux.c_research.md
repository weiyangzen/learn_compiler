# Research: sources/bpf-next/drivers/pinctrl/bcm/pinctrl-ns2-mux.c

Source group: `group-002996-ec5ddac2f7be`
Grouped report: `Docs/researches/groups/group-002996-ec5ddac2f7be_research.md`

## `sources/bpf-next/drivers/pinctrl/bcm/pinctrl-ns2-mux.c`
Purpose: Broadcom Northstar2 pinctrl+pinmux driver with per-pin pinconf support and group-based muxing; it registers a platform pinctrl device for `brcm,ns2-pinmux`. Important symbols: `ns2_pins[]` defines 119 pins, only pins 63-118 carry pinconf metadata; `ns2_pin_groups[]` and `ns2_pin_functions[]` encode mux topology; `ns2_mux_log_init()` pre-seeds 19 mux slots matching hardware register layout; `ns2_pin_config_{get,set}()` maps generic pinconf to pull/slew/drive/input-enable register fields. Dependencies/integration: Linux pinctrl core, generic DT pinconf mapping, MMIO resources 0/1/2 for mux base0/base1/pinconf, and device tree compatible match. Risks: mux conflict prevention is stateful and only rejects second writes with different `alt`, so correctness depends on `mux_log` matching hardware boot state; pins with `.base = -1` reject pinconf; `ns2_pin_set_enable()`/`get_enable()` use inverted input-enable semantics that are easy to misread. Study notes: PWM muxing is separate (`NS2_PIN_MUX_BASE1`) and comment documents PWM only works when related MFIO group is first selected as GPIO.
