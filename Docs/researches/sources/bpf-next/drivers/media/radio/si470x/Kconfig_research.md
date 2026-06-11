# Research: sources/bpf-next/drivers/media/radio/si470x/Kconfig

Source group: `group-002228-0fa54fcdd270`
Grouped report: `Docs/researches/groups/group-002228-0fa54fcdd270_research.md`

## `sources/bpf-next/drivers/media/radio/si470x/Kconfig`
- Purpose: build-time configuration for the Si470x radio stack.
- Key symbols/config: `RADIO_SI470X` enables the common core, `USB_SI470X` and `I2C_SI470X` select the transport-specific drivers with the expected module names (`radio-si470x-common`, `radio-usb-si470x`, `radio-i2c-si470x`).
- Dependencies/integration: USB variant depends on `USB && RADIO_SI470X`; I2C variant depends on `I2C && RADIO_SI470X`; help text documents supported USB IDs and the dependency on ALSA USB audio for actual sound.
- Risks/study notes: band/region behavior is runtime/module-parameter driven, not Kconfig-driven; this file is the user-facing entry point for the shared/common vs transport split.
