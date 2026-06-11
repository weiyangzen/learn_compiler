# Research: sources/bpf-next/drivers/media/usb/dvb-usb/dibusb-mb.c

Source group: `group-002251-254c38939361`
Grouped report: `Docs/researches/groups/group-002251-254c38939361_research.md`

## `sources/bpf-next/drivers/media/usb/dvb-usb/dibusb-mb.c`
- Purpose: driver entrypoint and device tables for DiB3000M-B based `dibusb` USB DVB-T receivers.
- Important symbols: frontend attach `dibusb_dib3000mb_frontend_attach`; tuner attaches `dibusb_thomson_tuner_attach`, `dibusb_panasonic_tuner_attach`, `dibusb_tuner_probe_and_attach`; USB ID table `dibusb_dib3000mb_table`; multiple `dvb_usb_device_properties` instances for AN2135, AN2235, FX2, and Artec variants; `dibusb_probe`.
- Dependencies: uses common helpers from `dibusb-common.c`, demod attach `dib3000mb_attach`, tuner PLL attach `dvb_pll_attach`, and `struct dibusb_state` ops callbacks.
- Integration role: provides the actual module/USB driver wiring around the shared `dibusb` transport layer. The property blocks encode firmware names, bulk endpoints, remote mode, tuner attach choice, and supported cold/warm IDs.
- Risks: tuner auto-probe is heuristic (`0x60` probe, magic `0xfe` value means Thomson); property duplication across variants makes divergence easy; some IDs are noted as needing confirmation or being faulty.
- Study notes: compare the four property structs side by side; the main differences are USB controller type, firmware name, endpoint, and which tuner attach callback is used.
