# Research: sources/bpf-next/include/linux/comedi/comedi_pcmcia.h

Source group: `group-003749-32ab4c95c5e5`
Grouped report: `Docs/researches/groups/group-003749-32ab4c95c5e5_research.md`

## `sources/bpf-next/include/linux/comedi/comedi_pcmcia.h`
- Purpose: PCMCIA bus glue for COMEDI drivers.
- Important symbols/configuration: conversion helper, enable/disable with a caller-supplied configuration-check callback, auto-config/unconfig, register/unregister helpers, and `module_comedi_pcmcia_driver()`.
- Dependencies: PCMCIA CIS/device-service headers plus COMEDI core.
- Integration role: adapts COMEDI low-level drivers to PCMCIA probe/configuration and removal flows.
- Risks: configuration is partly callback-driven (`conf_check`), so correctness depends on low-level driver filtering card resources properly.
- Study notes: same overall pattern as the PCI/USB wrappers, but with more card-configuration involvement.
