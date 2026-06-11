# Research: sources/bpf-next/arch/mips/include/asm/octeon/cvmx-fpa.h

Source group: `group-000777-3101321630d7`
Grouped report: `Docs/researches/groups/group-000777-3101321630d7_research.md`

## `sources/bpf-next/arch/mips/include/asm/octeon/cvmx-fpa.h`
- Purpose: inline runtime interface to FPA pool management, plus metadata for pool bookkeeping.
- Important symbols: constants `CVMX_FPA_NUM_POOLS`, `CVMX_FPA_MIN_BLOCK_SIZE`, `CVMX_FPA_ALIGNMENT`; `cvmx_fpa_iobdma_data_t` encodes async alloc requests; `cvmx_fpa_pool_info_t` and external `cvmx_fpa_pool_info[]` track pool name, size, base, and starting element count.
- Core APIs: metadata getters `cvmx_fpa_get_name/base`, membership test `cvmx_fpa_is_member`, `cvmx_fpa_enable()` to turn on hardware and apply pass1 workarounds, `cvmx_fpa_alloc()`/`async_alloc()`, and `cvmx_fpa_free[_nosync]()` with DID-space encoding for returns.
- Dependencies/integration: includes `linux/delay.h`, `cvmx-address.h`, and `cvmx-fpa-defs.h`; depends on low-level MMIO helpers, `cvmx_octeon_is_pass1`, `cvmx_dprintf`, `CVMX_SYNCWS`, and later extern implementations `cvmx_fpa_shutdown_pool` and `cvmx_fpa_get_block_size`.
- Risks/study notes: `free_nosync` explicitly omits memory ordering and is only safe when the caller has already handled visibility; `cvmx_fpa_enable()` contains a pass1-specific mark register workaround and a comment noting a modeled read gap; pool membership checks rely on bookkeeping correctness, not hardware state.
