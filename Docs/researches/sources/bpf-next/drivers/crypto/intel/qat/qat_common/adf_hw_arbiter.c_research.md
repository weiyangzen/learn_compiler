# Research: sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_hw_arbiter.c

Source group: `group-001242-76b45e148387`
Grouped report: `Docs/researches/groups/group-001242-76b45e148387_research.md`

## `sources/bpf-next/drivers/crypto/intel/qat/qat_common/adf_hw_arbiter.c`
Purpose/role: programs the service arbiter, ring arbitration enable masks, and per-AE thread-to-arbiter mappings; also exposes a helper to disable one AE thread. Important symbols: `adf_init_arb()`, `adf_update_ring_arb()`, `adf_exit_arb()`, `adf_disable_arb_thd()`, and the `WRITE_CSR_ARB_*` macros.
Dependencies/integration: depends on transport bank CSR base addresses, hardware `get_arb_info()` and `get_arb_mapping()` hooks, CSR ops, and AE/thread numbering from common headers. Risks/study notes: the thread-disable mask math is layout-sensitive (`GENMASK(3, 0) << (thr * BIT(2))` assumes 4-bit fields per thread); there is little defensive validation of `ae`/`thr`, so callers must be trusted.
