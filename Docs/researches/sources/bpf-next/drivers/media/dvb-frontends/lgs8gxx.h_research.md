# Research: sources/bpf-next/drivers/media/dvb-frontends/lgs8gxx.h

Source group: `group-002117-cefaf88e787e`
Grouped report: `Docs/researches/groups/group-002117-cefaf88e787e_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/lgs8gxx.h`
Public config header for the shared LGS8GXX DTMB family driver. It defines product IDs, `struct lgs8gxx_config` (demod address, TS wiring, IF/ADC settings, ADC range, tuner slave address), and the Kconfig-guarded `lgs8gxx_attach()` prototype.

Its integration role is to let board code describe analog front-end and transport-stream wiring without exposing register details. Study note: product selection strongly changes code paths in `lgs8gxx.c`, so the `prod` value is effectively the primary mode selector.
