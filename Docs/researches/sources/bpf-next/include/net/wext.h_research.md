# Research: sources/bpf-next/include/net/wext.h

Source group: `group-003841-c7f766a5d2b3`
Grouped report: `Docs/researches/groups/group-003841-c7f766a5d2b3_research.md`

## `sources/bpf-next/include/net/wext.h`

- Purpose: wireless extensions compatibility declarations with config-dependent stubs.
- Important symbols/configuration: ioctl handlers under `CONFIG_WEXT_CORE`, proc hooks under `CONFIG_WEXT_PROC`, private ioctl helpers under `CONFIG_WEXT_PRIV`.
- Dependencies: `iw_handler.h`, net namespace, net_device wireless stats.
- Integration role: lets legacy wireless userspace interfaces compile even when feature subsets are disabled.
- Risks/study notes: disabled configurations return `-EINVAL` or `NULL` macros rather than missing symbols, so callers need runtime error handling rather than assuming support.
