# Research: sources/bpf-next/drivers/infiniband/hw/mthca/mthca_profile.h

Source group: `group-002003-ea9d4fa4ae75`
Grouped report: `Docs/researches/groups/group-002003-ea9d4fa4ae75_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_profile.h`
- Purpose: declares the requested profile shape and the `mthca_make_profile()` entry point.
- Important symbols: `struct mthca_profile` fields are count/size knobs for QP, SRQ, CQ, MCG, MPT, MTT, UDAV, UAR, UARC, and reserved FMR MTTs.
- Dependencies: includes device and command headers because the API mutates `struct mthca_dev_lim` and `struct mthca_init_hca_param`.
- Integration role: configuration contract between probe/init code and profile calculator.
- Risks: all fields are plain `int`; no validation is expressed here, so callers must rely on `mthca_make_profile()` behavior.
- Study notes: this header is declarative only; actual semantics of each count come from `mthca_profile.c`.
