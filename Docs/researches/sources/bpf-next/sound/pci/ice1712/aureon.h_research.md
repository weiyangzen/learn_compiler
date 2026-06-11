# Research: sources/bpf-next/sound/pci/ice1712/aureon.h

Source group: `group-004247-63c5f41f54ad`
Grouped report: `Docs/researches/groups/group-004247-63c5f41f54ad_research.md`

## `sources/bpf-next/sound/pci/ice1712/aureon.h`
- Header for the Aureon/Prodigy VT1724 backend: declares supported subvendor IDs, exported card table `snd_vt1724_aureon_cards[]`, and the GPIO bit assignments used by `aureon.c`.
- The device-description macro enumerates all supported board names; subvendor constants distinguish Aureon 5.1/7.1 models and Prodigy 7.1 / LT / XT.
- GPIO definitions encode three control domains: CS8415/WM8770 SPI lines, the custom AC97/Xilinx latch interface, and Prodigy-specific alternate wiring (`PRODIGY_*` bits).
- Study note: almost every interesting hardware transaction in `aureon.c` depends on these bit assignments, so this header is effectively the board ABI between generic VT1724 code and vendor-specific codec wiring.
