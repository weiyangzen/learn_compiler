# Research: sources/bpf-next/drivers/gnss/Makefile

Source group: `group-001304-ca21238ba8ae`
Grouped report: `Docs/researches/groups/group-001304-ca21238ba8ae_research.md`

## `sources/bpf-next/drivers/gnss/Makefile`
Purpose: build wiring for the GNSS core and transport drivers.

Important symbols/configuration: `gnss.o` is built from `core.o`; `gnss-serial.o`, `gnss-mtk.o`, `gnss-sirf.o`, `gnss-ubx.o`, and `gnss-usb.o` map directly to `serial.c`, `mtk.c`, `sirf.c`, `ubx.c`, and `usb.c`.

Dependencies/integration: `CONFIG_GNSS_SERIAL` is an internal shared layer consumed by MTK and UBX serial drivers, while SiRF implements its own more complex serial/power logic.

Risks/study notes: normal kbuild fan-out; useful for understanding which objects define reusable helpers versus end-user modules.
