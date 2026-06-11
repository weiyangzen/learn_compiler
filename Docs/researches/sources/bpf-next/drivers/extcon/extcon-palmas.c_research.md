# Research: sources/bpf-next/drivers/extcon/extcon-palmas.c

Source group: `group-001285-4b70837d856e`
Grouped report: `Docs/researches/groups/group-001285-4b70837d856e_research.md`

## `sources/bpf-next/drivers/extcon/extcon-palmas.c`
Purpose: TI Palmas/TWL6035 USB transceiver extcon driver handling VBUS and ID detection via PMIC IRQs or optional GPIO fallbacks.

Important symbols/configuration:
- `palmas_extcon_cable[]` exposes only `EXTCON_USB` and `EXTCON_USB_HOST`.
- `palmas_vbus_irq_handler()` updates device-mode state from PMIC interrupt line-state register.
- `palmas_id_irq_handler()` updates host-mode state from USB ID latch/source registers and clears latch bits.
- `palmas_gpio_id_detect()` and `palmas_gpio_id_irq_handler()` provide GPIO-based ID detection with optional software debounce.
- `palmas_enable_irq()` enables PMIC comparators/interrupts and performs cold-plug checks by directly invoking handlers after setup.

Dependencies/integration:
- Depends on `struct palmas_usb` and `struct palmas` definitions from the PMIC MFD layer; this file only manipulates fields exposed there.
- Reads DT booleans `ti,wakeup`, `ti,enable-id-detection`, `ti,enable-vbus-detection`; can switch to GPIO detection if `id`/`vbus` GPIOs are present.
- Uses regmap IRQ virqs from `palmas->irq_data` for PMIC interrupt routing and extcon for exported cable states.

Risks:
- Most `palmas_read()`/`palmas_write()` calls ignore return codes, so transient bus failures may silently desynchronize state.
- `palmas_gpio_id_detect()` updates host state only; GPIO VBUS fallback still reuses PMIC-oriented `palmas_vbus_irq_handler()`, so correctness depends on PMIC line-state semantics plus earlier GPIO remux.
- `msleep(30)` cold-plug delay is hardcoded and part-specific.

Study notes:
- The driver supports two detection architectures: PMIC comparator IRQs and GPIO-based sensing. Probe explicitly disables PMIC-mode booleans when GPIO descriptors exist.
- Suspend/resume only manage wake IRQs and re-run GPIO/PMIC detection on resume; no explicit state cache is kept here beyond `linkstat`.
