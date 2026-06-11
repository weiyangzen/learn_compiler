# Research: sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_sp.c

Source group: `group-002456-cce96acdc367`
Grouped report: `Docs/researches/groups/group-002456-cce96acdc367_research.md`

## `sources/bpf-next/drivers/net/ethernet/freescale/fman/fman_sp.c`
Purpose: shared support routines for FMan “storage profile” style buffer layout handling. Important symbols: `fman_sp_set_buf_pools_in_asc_order_of_buf_sizes()` sorts pool IDs by buffer size while also filling direct-lookup `sizes_array`; `fman_sp_build_buffer_struct()` computes internal-context copy layout, exported buffer offsets, and start margin alignment. Dependencies/integration: called from `fman_port_init()` before hardware programming so Rx/Tx buffer prefix metadata matches BMI expectations. Risks/study notes: offset math assumes 16-byte granularity and reuses the same copied IC area for timestamp/hash when parser results are omitted; callers must size external buffers accordingly.
