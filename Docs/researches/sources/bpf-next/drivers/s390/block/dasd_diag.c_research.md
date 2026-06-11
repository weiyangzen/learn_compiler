# Research: sources/bpf-next/drivers/s390/block/dasd_diag.c

Source group: `group-003151-74af66305604`
Grouped report: `Docs/researches/groups/group-003151-74af66305604_research.md`

## `sources/bpf-next/drivers/s390/block/dasd_diag.c`

Purpose: z/VM DIAG discipline for DASD. It provides an alternative to channel-program I/O using `diag 0x250` block I/O calls, discovers device/block geometry, builds block requests into DIAG BIO lists, handles external interrupts, and plugs into the generic DASD discipline interface.

Important symbols/configuration:
- Constants: `DIAG_MAX_BLOCKS`, `DIAG_MAX_RETRIES`, `DIAG_TIMEOUT`.
- Private state: `struct dasd_diag_private` with DIAG characteristics, current I/O parameter blocks, partition-table block index, and `ccw_dev_id`.
- Request payload: `struct dasd_diag_req { block_count; bio[]; }`.
- Low-level DIAG helpers: `__dia250`, `dia250`, `mdsk_init_io`, `mdsk_term_io`.
- Error recovery: `dasd_diag_erp` tears down and reinitializes DIAG I/O environment.
- Discipline hooks: `dasd_start_diag`, `dasd_diag_term_IO`, `dasd_diag_check_device`, `dasd_diag_build_cp`, `dasd_diag_free_cp`, `dasd_diag_fill_info`, `dasd_diag_max_sectors`.
- Registered discipline object: `static struct dasd_discipline dasd_diag_discipline`.

Dependencies:
- z/VM-only environment via `machine_is_vm()`.
- s390 DIAG instructions and external interrupt routing (`register_external_irq(EXT_IRQ_CP_SERVICE, ...)`).
- DASD block/core interfaces for request allocation, scheduling, timers, and generic verify-path handling.
- CMS label parsing via `struct vtoc_cms_label`.

Integration role:
- Acts as one DASD discipline implementation, parallel to CCW-based disciplines.
- `dasd_diag_init()` publishes `dasd_diag_discipline_pointer`; the generic DASD framework selects and invokes these callbacks for eligible devices.
- Built requests do not create CCWs; instead they produce a linear array of `struct dasd_diag_bio` descriptors consumed by DIAG.

Risks:
- Architecture-specific ABI is tight: DIAG parameter blocks are packed/aligned, return code handling mixes condition code with DIAG rc, and external interrupt subcode selects 31-bit vs 64-bit interrupt parameter extraction.
- `dasd_diag_check_device()` probes block size by trying powers of two from 512 to `PAGE_SIZE`; failure modes here directly affect device usability.
- Read-only transitions are discovered dynamically via DIAG return code `4`, and are latched into `DASD_FLAG_DEVICE_RO`.
- `dasd_ext_handler()` trusts the interrupt parameter as a `struct dasd_ccw_req *` and validates it via magic/discipline name matching; corrupted or stale pointers would be serious.

Study notes:
- The discipline is intentionally thin: DIAG ERP is just “reestablish DIAG environment”, and `erp_action/postaction` both fall back to generic defaults.
- `dasd_diag_build_cp()` is the key translation point from Linux block requests to DIAG BIO descriptors.
- External interrupts complete async DIAG I/O; synchronous completions are also possible and are signaled back by `dasd_start_diag()` with special return handling.
