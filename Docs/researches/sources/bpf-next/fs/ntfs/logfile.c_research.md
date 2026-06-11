# Research: sources/bpf-next/fs/ntfs/logfile.c

Source group: `group-003632-9ddb37e9932d`
Grouped report: `Docs/researches/groups/group-003632-9ddb37e9932d_research.md`

## `sources/bpf-next/fs/ntfs/logfile.c`
- Purpose: validates NTFS `$LogFile` restart pages and can forcibly empty the journal by overwriting its clusters with `0xff`.
- Important symbols: validation pipeline is `ntfs_check_restart_page_header()` -> `ntfs_check_restart_area()` -> `ntfs_check_log_client_array()` -> `ntfs_check_and_load_restart_page()` -> `ntfs_check_logfile()`. `ntfs_empty_logfile()` walks the runlist and writes an all-`0xff` cluster buffer through `ntfs_bdev_write()`.
- Dependencies: logfile layout definitions, attribute/runlist helpers, MST fixup (`post_read_mst_fixup()`), block device and page-cache APIs.
- Integration role: mount-time journal sanity check and cleanup path. It determines whether the NTFS volume log is acceptable and tracks `NVolLogFileEmpty`.
- Risks: restart-page validation is deliberately conservative and only supports log version 1.1. It inspects raw mapped pages before knowing host/page-size compatibility, so offset math is critical. `ntfs_empty_logfile()` runs during sensitive mount-time state and treats later I/O errors as volume corruption.
- Study notes: the code only checks restart pages, not full log-record replay. Cleanliness is inferred from restart-page state, not by replaying transactions.
