# Research: sources/bpf-next/arch/mips/include/asm/octeon/octeon-model.h

Source group: `group-000781-c547399cc990`
Grouped report: `Docs/researches/groups/group-000781-c547399cc990_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/octeon-model.h`
Purpose: chip model/revision taxonomy and runtime matching logic. Important symbols: the many `OCTEON_CN*` / `OCTEON_CNF*` constants, mask/flag macros (`OM_IGNORE_REVISION`, `OM_MATCH_*`), `OCTEON_IS_MODEL()`, family helpers (`OCTEON_IS_OCTEON{1,2,3}`), and `cvmx_get_octeon_family()`.

Dependencies/integration: depends on `cvmx_get_proc_id()` / `cvmx_read_csr()` declarations and includes `octeon-feature.h` at the end to layer features on top of model detection. Risks/study notes: matching logic is nontrivial because CN3xxx and CN5xxx+ encode revisions differently; this header is the basis for nearly all per-model branches in the Octeon code.
