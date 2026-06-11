# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-asm.h

Source group: `group-000776-f21a814196cb`
Grouped report: `Docs/researches/groups/group-000776-f21a814196cb_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-asm.h`
Purpose: Octeon assembly helper macros for barriers, cache operations, prefetch hints, popcount, and `rdhwr`.

Important symbols/configuration:
- Defines `CVMX_SYNC`, `CVMX_SYNCW`, `CVMX_SYNCIOBDMA`, `CVMX_SYNCS`, `CVMX_SYNCWS_STR`.
- `__OCTEON__` selects Octeon-specific instructions like `syncw` and `synciobdma`; non-Cavium toolchains fall back to generic `sync`.
- Cache/prefetch helpers: `CVMX_PREPARE_FOR_STORE`, `CVMX_DONT_WRITE_BACK`, `CVMX_CACHE`, plus specific L2 operations.
- `CVMX_ICACHE_INVALIDATE`, `CVMX_DCACHE_INVALIDATE`, `CVMX_POP`, `CVMX_DPOP`, `CVMX_RDHWR`.

Dependencies:
- Includes `octeon-model.h`; also assumes `CVMX_TMP_STR` is defined elsewhere.

Integration role:
- Provides the basic inline-asm building blocks used by Octeon low-level runtime, drivers, and executive-style code.

Risks:
- Barrier semantics differ between Octeon and fallback builds; code depending on `syncw` behavior needs to stay on the intended toolchain/CPU path.
- Several macros are marked deprecated but still present, implying mixed old/new call sites.

Study notes:
- The comment on double `syncw` for CN3XXX errata is the key architectural detail.
- Many higher-level Octeon headers depend on this file’s macro vocabulary.
