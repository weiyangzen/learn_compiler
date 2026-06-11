# Research: sources/bpf-next/drivers/scsi/libfc/fc_libfc.h

Source group: `group-003217-63464d15a509`
Grouped report: `Docs/researches/groups/group-003217-63464d15a509_research.md`

## `sources/bpf-next/drivers/scsi/libfc/fc_libfc.h`
- Purpose: internal libfc declarations and debug/logging macros shared across libfc sources.
- Important symbols/config:
  - Logging bitmasks: `FC_LIBFC_LOGGING`, `FC_LPORT_LOGGING`, `FC_FCP_LOGGING`, `FC_SCSI_LOGGING`, etc.
  - Debug wrappers such as `FC_FCP_DBG`, `FC_LPORT_DBG`, `FC_RPORT_DBG`.
  - Declarations for provider tables, setup/teardown entry points, DDP helpers, and `fc_copy_buffer_to_sglist()`.
- Dependencies/integration:
  - Includes no implementation logic, but all major libfc .c files depend on these macros and prototypes.
  - `FC_FCP_DBG` reaches through `seq_ptr` into `fc_seq_exch()` for XID logging.
- Integration role:
  - Defines the shared internal interface contract for the libfc subsystem.
- Risks:
  - Debug macros do real work and dereference live objects; enabling logging in unstable paths can expose additional timing/observability complexity.
- Study notes:
  - Read this first if tracing logs or trying to map provider roles across the rest of the directory.
