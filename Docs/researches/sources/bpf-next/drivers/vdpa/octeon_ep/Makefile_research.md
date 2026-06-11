# Research: sources/bpf-next/drivers/vdpa/octeon_ep/Makefile

Source group: `group-003467-350e9807405d`
Grouped report: `Docs/researches/groups/group-003467-350e9807405d_research.md`

## `sources/bpf-next/drivers/vdpa/octeon_ep/Makefile`
Build rule for the Octeon endpoint vDPA driver: links `octep_vdpa_main.o` and `octep_vdpa_hw.o` into `octep_vdpa.o` under `CONFIG_OCTEONEP_VDPA`. This indicates a two-part split between generic driver logic and hardware access, though only the shared header is visible here.
