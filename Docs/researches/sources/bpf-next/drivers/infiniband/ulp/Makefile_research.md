# Research: sources/bpf-next/drivers/infiniband/ulp/Makefile

Source group: `group-002010-9cd0e45cd8ea`
Grouped report: `Docs/researches/groups/group-002010-9cd0e45cd8ea_research.md`

## `sources/bpf-next/drivers/infiniband/ulp/Makefile`
- Purpose: build-selection file for InfiniBand upper-layer protocols.
- Important symbols/configuration: `obj-$(CONFIG_INFINIBAND_*) += ...` conditionally includes `ipoib/`, `srp/`, `srpt/`, `iser/`, `isert/`, and `rtrs/`.
- Dependencies/integration: standard kernel Kbuild glue; this file only decides which ULP subdirectories participate in the build.
- Risks: none in code logic; behavior is purely configuration-driven.
- Study notes: included here as build context. It is separate from SIW and shows that `ipoib` is one of several ULP modules under `drivers/infiniband/ulp`.
