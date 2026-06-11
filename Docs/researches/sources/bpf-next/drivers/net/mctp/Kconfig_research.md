# Research: sources/bpf-next/drivers/net/mctp/Kconfig

Source group: `group-002687-f51940124016`
Grouped report: `Docs/researches/groups/group-002687-f51940124016_research.md`

## `sources/bpf-next/drivers/net/mctp/Kconfig`
- Purpose: build-time menu for MCTP transport drivers under `if MCTP`, covering serial, SMBus/I2C, I3C, and USB transports.
- Important symbols/configuration: `MCTP_SERIAL`, `MCTP_SERIAL_TEST`, `MCTP_TRANSPORT_I2C`, `MCTP_TRANSPORT_I3C`, `MCTP_TRANSPORT_USB`; notable selects are `CRC_CCITT` for serial and `MCTP_FLOWS` for I2C.
- Dependencies: serial requires `TTY`; serial tests require built-in serial plus `KUNIT`; I2C transport depends on `I2C`, `I2C_SLAVE`, and accommodates modular `I2C_MUX`; I3C and USB depend on their respective subsystems.
- Integration role: declares which transport driver objects are eligible for compilation and documents their transport binding/spec provenance.
- Risks: transport availability and testability are constrained by dependency combinations; `MCTP_SERIAL_TEST` only builds when serial is built-in (`=y`), not modular.
- Study notes: this file is the authoritative source for feature gating in this subset; pair it with `drivers/net/mctp/Makefile` to see object mapping.
