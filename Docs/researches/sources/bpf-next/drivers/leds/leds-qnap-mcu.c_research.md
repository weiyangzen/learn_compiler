# Research: sources/bpf-next/drivers/leds/leds-qnap-mcu.c

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/leds-qnap-mcu.c`
Purpose: LED frontend for QNAP MCU-backed devices, exposing HDD error LEDs, optional USB LED, and paired red/green status LEDs through the LED class.

Important symbols/configuration: three device-specific state machines are modeled by `qnap_mcu_err_led`, `qnap_mcu_usb_led`, and `qnap_mcu_status`; callbacks build short MCU command packets and send them through `qnap_mcu_exec_with_ack()`. `qnap_mcu_status_led_encode()` is the core policy function translating combined red/green modes into one MCU byte.

Dependencies/integration: depends on the parent QNAP MCU MFD (`struct qnap_mcu`) and variant platform data (`num_drives`, `usb_led`). Probe registers one error LED per drive, optionally one USB LED, and always two status LEDs.

Risks/study notes: this file assumes command-level coordination with other MCU users; comments note that the USB LED control byte is shared with buzzer control in another driver. The paired-status implementation uses a self-pointer trick (`red.red = &status->red`) so `statusled_to_qnap_mcu_status()` can recover the container; correct but easy to misread during maintenance.
