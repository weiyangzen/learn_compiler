# Research: sources/bpf-next/arch/powerpc/platforms/pseries/of_helpers.h

Source group: `group-000850-6586aa10b45d`
Grouped report: `Docs/researches/groups/group-000850-6586aa10b45d_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/of_helpers.h`
- Purpose: header declaration for pSeries OF helper APIs.
- Important symbols/config: declares `pseries_of_derive_parent(const char *path)`.
- Dependencies: `linux/of.h`.
- Integration role: exposes the helper to other pSeries platform code.
- Risks: minimal; consumers still need to know that the implementation returns `ERR_PTR()` rather than `NULL` on failure.
- Study notes: this header does not declare `of_read_drc_info_cell()`, which is exported separately via the wider OF/PowerPC headers.
