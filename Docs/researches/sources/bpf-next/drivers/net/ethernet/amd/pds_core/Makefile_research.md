# Research: sources/bpf-next/drivers/net/ethernet/amd/pds_core/Makefile

Source group: `group-002387-b06b1ce4deaf`
Grouped report: `Docs/researches/groups/group-002387-b06b1ce4deaf_research.md`

## `sources/bpf-next/drivers/net/ethernet/amd/pds_core/Makefile`
Build glue for the Pensando/AMD core driver module `pds_core.o`; it aggregates `main`, `devlink`, `auxbus`, `dev`, `adminq`, `core`, `debugfs`, and `fw`. Study note: this file shows the subsystem split clearly, with transport/lifecycle in `main`/`core`, command and firmware plumbing in `dev`/`adminq`/`fw`, and management surfaces in `devlink`/`debugfs`/`auxbus`.
