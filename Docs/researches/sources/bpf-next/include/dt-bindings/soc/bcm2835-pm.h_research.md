# Research: sources/bpf-next/include/dt-bindings/soc/bcm2835-pm.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/dt-bindings/soc/bcm2835-pm.h`
BCM2835 power-domain and reset ID binding header. It defines domain indices (`BCM2835_POWER_DOMAIN_*`, plus `COUNT`) and a separate small reset namespace (`BCM2835_RESET_*`); integration is with the BCM2835 PM driver and DTS references. Risk/study note: two different resource spaces live in one file, so consumers must not mix domain IDs with reset IDs.
