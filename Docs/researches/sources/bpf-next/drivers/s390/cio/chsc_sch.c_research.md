# Research: sources/bpf-next/drivers/s390/cio/chsc_sch.c

Source group: `group-003156-875e7690b54f`
Grouped report: `Docs/researches/groups/group-003156-875e7690b54f_research.md`

## `sources/bpf-next/drivers/s390/cio/chsc_sch.c`
Purpose: driver for CHSC subchannels and user-facing misc device `/dev/chsc`, including synchronous/asynchronous CHSC submission and ioctl marshalling.

- Important symbols: `chsc_subchannel_driver` binds `SUBCHANNEL_TYPE_CHSC`; `chsc_async()` finds a free enabled CHSC subchannel and interprets CHSC condition codes; `chsc_examine_irb()` maps channel-status bits to Linux errors after async completion.
- User interface: `CHSC_START`, `CHSC_START_SYNC`, info ioctls (`*_CHANNEL_PATH`, `*_CU`, `*_SCH_CU`, `*_CI`, `*_CCL`, `*_CPD`, `*_DCAL`), and one-shot `CHSC_ON_CLOSE_SET/REMOVE`.
- Dependencies: `cio_irb`, CSS driver registration, ISC registration, miscdevice, user-copy helpers, request structs from `asm/chsc.h`.
- Integration role: exposes privileged CHSC operations to userspace while reusing the in-kernel CHSC subchannel transport.
- Risks: single-open gate via `atomic_t chsc_ready_for_use`; `on_close` state is global, mutex-protected, and freed on release regardless of command success; async path depends on request ownership via subchannel private state and `get_device/put_device`.
- Study notes: async CHSC returns `cc==1` as in-progress and manually marks `SCSW_FCTL_START_FUNC` in cached SCSW.
