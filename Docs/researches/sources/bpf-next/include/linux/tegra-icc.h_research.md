# Research: sources/bpf-next/include/linux/tegra-icc.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/tegra-icc.h`
- Purpose: Tegra interconnect client type and BPMP client-ID definitions.
- Important symbols: `enum tegra_icc_client_type`; a long list of `TEGRA_ICC_BPMP_*` numeric IDs.
- Dependencies: none beyond standard preprocessing.
- Integration role: shared numeric contract between Tegra interconnect consumers and BPMP-facing code.
- Risks/study notes: this is effectively an ID registry; correctness depends on exact numeric stability, especially if firmware and kernel must agree.
