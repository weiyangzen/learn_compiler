# Research: sources/bpf-next/drivers/clk/hisilicon/crg.h

Source group: `group-001102-5811ec87ec24`
Grouped report: `Docs/researches/groups/group-001102-5811ec87ec24_research.md`

## `sources/bpf-next/drivers/clk/hisilicon/crg.h`
Purpose: small glue header defining `hisi_crg_funcs` and `hisi_crg_dev` for platform-style HiSilicon CRG drivers. It abstracts “register/unregister clocks” away from the common probe/remove path.
Dependencies/integration: used by `crg-hi3516cv300.c` and `crg-hi3798cv200.c`, alongside reset and clock helper layers.
Risks/study notes: minimal abstraction; it assumes a reset controller is always co-owned with the clock provider in `hisi_crg_dev`, even though register callbacks themselves only manage clocks.
