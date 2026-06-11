# Research: sources/bpf-next/drivers/s390/block/dasd_fba.c

Source group: `group-003152-83fefa28f5c3`
Grouped report: `Docs/researches/groups/group-003152-83fefa28f5c3_research.md`

## `sources/bpf-next/drivers/s390/block/dasd_fba.c`

Purpose: FBA DASD discipline for fixed-block-architecture devices. It is much smaller than ECKD: probe/read characteristics, compute geometry, build normal READ/WRITE/DEFINE-EXTENT/LOCATE CCW chains, support discard/write-zeroes, and provide minimal ERP/device-change handling.

Important symbols/configuration:
- Driver/discipline registration: `dasd_fba_ids`, `dasd_fba_driver`, `dasd_fba_discipline`, `dasd_fba_init`, `dasd_fba_cleanup`.
- Protocol helpers: local `define_extent`, `locate_record`, FBA opcodes `DASD_FBA_CCW_*`.
- Startup: `dasd_fba_check_characteristics`, `dasd_fba_do_analysis`, `dasd_fba_fill_geometry`.
- I/O builders: `dasd_fba_build_cp_regular`, `dasd_fba_build_cp_discard`, `dasd_fba_build_cp`.
- Discard helper logic: `ccw_write_no_data`, `ccw_write_zero`, `count_ccws`.
- Teardown/logging: `dasd_fba_free_cp`, `dasd_fba_dump_sense`, `dasd_fba_dump_sense_dbf`.

Dependencies:
- Depends on `dasd_int.h` for the generic DASD core and on `dasd_fba.h` for FBA wire-format structs.
- Uses block-layer request iteration, IDAL helpers, channel I/O APIs, and the generic DASD probe/online/path code.

Integration role:
- Provides the alternate DASD discipline for FBA hardware. It plugs into the same generic DASD framework as ECKD but skips the alias/path/feature complexity and always allocates a block device.

Risks:
- Discard support encodes a z/VM-specific alignment workaround: unaligned ends are explicitly zero-written while aligned middle ranges use “write with no data payload” semantics. That behavior is easy to misunderstand.
- Like ECKD, the request builders manually assemble DMA/IDAW-backed channel programs, so buffer alignment and segment sizing are correctness-critical.
- ERP behavior is minimal; most failures just reuse the default retry logic.

Study notes:
- Start with `dasd_fba_build_cp_regular`; it is the clearest example of how the DASD core expects a discipline to translate requests into CCWs.
- `has_discard = true` is meaningful here because discard is implemented as protocol behavior, not just block-layer advertisement.
