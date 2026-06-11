# Research: sources/bpf-next/drivers/infiniband/sw/Makefile

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/sw/Makefile`
Purpose: top-level build wiring for software RDMA providers.

Important configuration: conditionally builds `rdmavt/`, `rxe/`, and `siw/` based on their Kconfig symbols.

Integration role: places `rdmavt` alongside other software providers in the RDMA subsystem.

Risks/study notes: useful only as build topology; it shows `rdmavt` is a shared library-style provider rather than a hardware-specific driver.
