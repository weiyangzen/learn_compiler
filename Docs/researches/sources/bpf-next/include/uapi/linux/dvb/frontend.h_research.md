# Research: sources/bpf-next/include/uapi/linux/dvb/frontend.h

Source group: `group-003869-f5816dcce4f5`
Grouped report: `Docs/researches/groups/group-003869-f5816dcce4f5_research.md`

## `sources/bpf-next/include/uapi/linux/dvb/frontend.h`
- Large DVB frontend tuning/control UAPI: capability enums, delivery-system/modulation/FEC/tone/voltage/property IDs, `dvb_frontend_info`, DiSEqC structs, quality/stat structs (`dtv_stats`, `dtv_fe_stats`), DVBv5 property transport (`dtv_property`, `dtv_properties`), and a deprecated DVBv3 compatibility block.
- Integration role is the main userspace tuning ABI; study the DVBv5 property model first, then the legacy `FE_SET_FRONTEND` path, and note ABI risks from packed structs carrying userspace pointers (`props`, `buffer.reserved2`) and the coexistence of deprecated and current ioctl families.
