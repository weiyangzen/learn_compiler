# Research: sources/bpf-next/arch/s390/include/asm/chpid.h

Source group: `group-000864-627d92b06490`
Grouped report: `Docs/researches/groups/group-000864-627d92b06490_research.md`

## `sources/bpf-next/arch/s390/include/asm/chpid.h`
Purpose/role: channel-path identifier utilities and the format-0 channel-path descriptor layout. It provides `struct channel_path_desc_fmt0` and small helpers to initialize, compare, iterate, and validate `struct chp_id`.

Dependencies/integration: used by channel-subsystem management code. Study note: iteration is limited by `__MAX_CSSID`/`__MAX_CHPID` and encodes the architecture’s CSSID/CHPID scan order.
