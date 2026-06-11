# Research: sources/bpf-next/drivers/media/usb/dvb-usb/dibusb-mc-common.c

Source group: `group-002251-254c38939361`
Grouped report: `Docs/researches/groups/group-002251-254c38939361_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/dibusb-mc-common.c`
- Purpose: shared frontend/tuner attach logic for DiB3000MC/P-based `dibusb` devices.
- Important symbols: AGC/config tables `dib3000p_mt2060_agc_config`, `stk3000p_dib3000p_config`, `dib3000p_panasonic_agc_config`, `mod3000p_dib3000p_config`; exported attach helpers `dibusb_dib3000mc_frontend_attach` and `dibusb_dib3000mc_tuner_attach`.
- Dependencies: `dib3000mc_attach`, `dib3000mc_pid_parse/control`, `dib3000mc_get_tuner_i2c_master`, `dib3000mc_set_config`, `mt2060_attach`, `dvb_pll_attach`, `dibusb_read_eeprom_byte`, plus USB vendor/product checks from descriptors.
- Integration role: used by `dibusb-mc.c` device properties; after demod attach it installs PID parse/control callbacks into `struct dibusb_state`, then calibrates IF and attaches either MT2060 or fallback Panasonic PLL tuner.
- Risks: EEPROM-based IF calibration is device-specific and magic-value heavy; attach falls back silently from MT2060 to PLL path; code mutates demod config after tuner detection, so debugging requires tracking both branches.
- Study notes: the main logic is “try both demod I2C addresses, then choose tuner path based on hardware detection and EEPROM calibration.”
