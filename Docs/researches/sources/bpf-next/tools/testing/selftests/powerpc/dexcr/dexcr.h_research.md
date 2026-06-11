# Research: sources/bpf-next/tools/testing/selftests/powerpc/dexcr/dexcr.h

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/dexcr/dexcr.h`
Purpose: shared DEXCR metadata and prototypes. Important content is the `DEXCR_PR_BIT()` mapping, the `dexcr_aspect` table describing user-visible aspects and prctl selectors, raw hash instruction encoders, and the `enum dexcr_source`. Integration-wise this is the contract between tests/tools and the helper implementation; study note: `PHIE` is documented but deliberately not prctl-configurable (`prctl = -1`).
