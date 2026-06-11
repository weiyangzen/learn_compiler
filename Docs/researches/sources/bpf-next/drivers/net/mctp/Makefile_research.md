# Research: sources/bpf-next/drivers/net/mctp/Makefile

Source group: `group-002687-f51940124016`
Grouped report: `Docs/researches/groups/group-002687-f51940124016_research.md`

## `sources/bpf-next/drivers/net/mctp/Makefile`
- Purpose: maps enabled MCTP transport config symbols to built objects.
- Important symbols/configuration: `CONFIG_MCTP_SERIAL -> mctp-serial.o`, `CONFIG_MCTP_TRANSPORT_I2C -> mctp-i2c.o`, `CONFIG_MCTP_TRANSPORT_I3C -> mctp-i3c.o`, `CONFIG_MCTP_TRANSPORT_USB -> mctp-usb.o`.
- Dependencies: purely consumes Kconfig outputs; no extra build rules or composite objects are defined in the visible file.
- Integration role: this is the minimal build glue turning MCTP transport feature selections into compiled driver units.
- Risks: none visible in isolation beyond ordinary Kconfig/Makefile drift if a config symbol or object filename changes without the other.
- Study notes: useful as a manifest of transport implementation filenames; it confirms there is one object per transport in this subset.
