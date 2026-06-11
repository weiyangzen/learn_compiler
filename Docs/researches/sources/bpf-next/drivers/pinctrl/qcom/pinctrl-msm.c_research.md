# Research: sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm.c

Source group: `group-003027-74ce58da5754`
Grouped report: `Docs/researches/groups/group-003027-74ce58da5754_research.md`

## `sources/bpf-next/drivers/pinctrl/qcom/pinctrl-msm.c`
- Generic Qualcomm TLMM backend implementing pinctrl, pinmux, pinconf, GPIO, IRQ, wake IRQ bridging, suspend/resume hooks, and `ps_hold` restart/poweroff support. All SoC files in this subset are mostly data providers for this engine.
- `struct msm_pinctrl` is the central runtime state: it stores the registered pinctrl/gpio objects, parent IRQ, register bases, SoC metadata, and bitmaps for enabled IRQs, dual-edge emulation, wake-IRQ-skipped lines, mux-disabled IRQs, and pins that have ever been used as GPIO.
- Important behavior:
  - `msm_pinmux_set_mux()` finds the requested function index, disables GPIO IRQ delivery when muxing away, avoids first-use output glitches by mirroring input state before switching to GPIO, and handles eGPIO ownership specially.
  - `msm_config_group_get/set()` maps generic pinconf params to TLMM register fields, including special I2C pull-up handling and the intentionally historical `PIN_CONFIG_INPUT_ENABLE` behavior that actually disables output.
  - GPIO IRQ code supports both native and software dual-edge handling, wake-parent delegation via `skip_wake_irqs`, and optional interrupt routing through SCM calls for compatible hardware.
- Integration role: `msm_pinctrl_probe()` maps resources, registers pinctrl and generic pinfunctions, initializes the gpiochip/irqchip, installs optional `ps_hold` reboot/poweroff hooks, and exports `msm_pinctrl_dev_pm_ops`.
- Risks: this file assumes SoC tables are exact; wrong bit positions or function indices produce silent hardware misbehavior. The dual-edge retry loops can still fail, `MAX_NR_GPIO` caps supported GPIOs at 300, and the SCM interrupt-routing path only uses `phys_base[0]`. Study note: understanding this file is prerequisite to reading any Qualcomm per-SoC pinctrl data file.
