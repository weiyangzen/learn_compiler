# Research: sources/bpf-next/drivers/md/dm-vdo/errors.h

Source group: `group-002086-4783109cb45f`
Grouped report: `Docs/researches/groups/group-002086-4783109cb45f_research.md`

## `sources/bpf-next/drivers/md/dm-vdo/errors.h`
Purpose: declares the internal UDS status-code namespace and public error utility APIs. Important symbols: `enum uds_status_codes` beginning at `UDS_ERROR_CODE_BASE = 1024`, buffer size caps `VDO_MAX_ERROR_*`, `struct error_info`, and prototypes for stringification/translation/registration. Dependencies/integration: included by modules that return UDS codes instead of raw errno; establishes the shared contract used by `errors.c` and indexer/VDO components. Risks/study notes: status values intentionally differ from kernel errno space, so callers must know whether a function returns `VDO_SUCCESS`/UDS codes or negative errno.
