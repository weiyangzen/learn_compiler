# Research: sources/bpf-next/drivers/media/pci/cx23885/altera-ci.h

Source group: `group-002159-5a9141f4f708`
Grouped report: `Docs/researches/groups/group-002159-5a9141f4f708_research.md`

## `sources/bpf-next/drivers/media/pci/cx23885/altera-ci.h`
- Purpose: defines FPGA GPIO bit masks, the CI configuration callback struct, and build-dependent prototypes/stubs.
- Important symbols: `ALT_*` bit masks, `struct altera_ci_config { dev, adapter, demux, fpga_rw }`, real declarations under `IS_REACHABLE(CONFIG_MEDIA_ALTERA_CI)`, and warning stubs otherwise.
- Dependencies: DVB demux types and Kconfig reachability.
- Integration role: header used by board setup code to wire cx23885-specific low-level GPIO access into the generic Altera CI implementation.
- Risks: stubbed no-op behavior when disabled can mask missing CI support unless callers check runtime effects carefully.
- Study notes: this header formalizes the narrow hardware abstraction boundary for `altera-ci.c`.
