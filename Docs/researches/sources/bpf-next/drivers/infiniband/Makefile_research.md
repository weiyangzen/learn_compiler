# Research: sources/bpf-next/drivers/infiniband/Makefile

Source group: `group-001963-f18c9b00a2b0`
Grouped report: `Docs/researches/groups/group-001963-f18c9b00a2b0_research.md`

## `sources/bpf-next/drivers/infiniband/Makefile`
- **Purpose:** Top-level build composition for the InfiniBand tree.
- **Key symbols/config:** `obj-$(CONFIG_INFINIBAND) += core/ hw/ ulp/ sw/`.
- **Dependencies:** Only `CONFIG_INFINIBAND`.
- **Integration role:** Pulls in core stack, hardware providers, upper-layer protocols, and software transports when the subsystem is enabled.
- **Risks / study notes:** This is pure aggregation; per-feature granularity lives in sub-Makefiles and Kconfig.
