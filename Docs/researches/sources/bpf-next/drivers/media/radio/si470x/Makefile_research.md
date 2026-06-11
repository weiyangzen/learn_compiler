# Research: sources/bpf-next/drivers/media/radio/si470x/Makefile

Source group: `group-002228-0fa54fcdd270`
Grouped report: `Docs/researches/groups/group-002228-0fa54fcdd270_research.md`

## `sources/bpf-next/drivers/media/radio/si470x/Makefile`
- Purpose: ties Kconfig selections to the three Si470x object files.
- Key symbols/config: `CONFIG_RADIO_SI470X` builds `radio-si470x-common.o`, while `CONFIG_USB_SI470X` and `CONFIG_I2C_SI470X` add the USB and I2C frontends.
- Dependencies/integration: reflects the architecture directly: one shared core plus two transport backends.
- Risks/study notes: no unusual build logic; if behavior differs across transports, look in the backend files rather than here.
