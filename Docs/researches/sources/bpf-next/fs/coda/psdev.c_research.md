# Research: sources/bpf-next/fs/coda/psdev.c

Source group: `group-003557-675785afdc19`
Grouped report: `Docs/researches/groups/group-003557-675785afdc19_research.md`

## `sources/bpf-next/fs/coda/psdev.c`
Purpose: implements the `/dev/coda` pseudo-device used for bidirectional kernel/Venus communication and module init/exit. Key symbols: global `coda_comms[MAX_CODADEVS]`, `coda_psdev_{open,read,write,poll,release,ioctl}`, device/class registration in `init_coda_psdev()`, and overall module bootstrap in `init_coda()`/`exit_coda()`. Dependencies include waitqueues, request lists (`vc_pending`, `vc_processing`), the upcall/downcall request format, sysctl registration, and the filesystem type from `inode.c`. Integration role: this is the transport layer all Coda upcalls/downcalls ride on; risks/study notes include namespace restrictions on open, queue-driven matching by `unique`, special-case `CODA_OPEN_BY_FD` fd-to-file conversion, async request cleanup, and potential sensitivity to device shutdown while requests are in flight.
