# Research: sources/bpf-next/tools/testing/selftests/powerpc/mce/vas-api.h

Source group: `group-004660-6bda4b28e732`
Grouped report: `Docs/researches/groups/group-004660-6bda4b28e732_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/mce/vas-api.h`
Local UAPI fragment for VAS TX window setup: defines `VAS_TX_WIN_OPEN`, `VAS_TX_WIN_FLAG_QOS_CREDIT`, and `struct vas_tx_win_open_attr`. It is shared by the mce and nx-gzip tests; study focus is ABI shape and ioctl encoding, not behavior.
