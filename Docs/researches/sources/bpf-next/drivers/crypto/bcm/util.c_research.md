# Research: sources/bpf-next/drivers/crypto/bcm/util.c

Source group: `group-001224-9d881be293c8`
Grouped report: `Docs/researches/groups/group-001224-9d881be293c8_research.md`

## `sources/bpf-next/drivers/crypto/bcm/util.c`
- Purpose: support code for the Broadcom SPU drivers: scatterlist slicing/copying, counter increment, synchronous software hashing fallback, debugfs stats export, and CCM integer formatting.
- Important symbols/dependencies: `spu_sg_at_offset()`, `spu_sg_count()`, `spu_msg_sg_add()`, `sg_copy_part_{to,from}_buf()`, `add_to_ctr()`, `do_shash()`, `spu_alg_name()`, `spu_setup_debugfs()`, `format_value_ccm()`; depends on Linux scatterlist, shash, debugfs, MMIO, and external Broadcom driver state (`bcm_device_private`, `iproc_priv`, counters in `cipher.h`).
- Risks/study notes: helpers return partial/zero results instead of hard-failing in some paths, so callers must validate lengths carefully; debugfs reporting reads live counters and MMIO state only for SPU-M; debug-only dump paths can sleep, which is useful for traceability but can distort timing badly.
