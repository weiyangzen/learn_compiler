# Research: sources/bpf-next/drivers/media/dvb-frontends/gp8psk-fe.h

Source group: `group-002116-f424c0d2916d`
Grouped report: `Docs/researches/groups/group-002116-f424c0d2916d_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/gp8psk-fe.h`
Defines the firmware/USB command ABI for `gp8psk-fe.c`: request IDs, status bitmasks, modulation constants, firmware revision helpers, and the callback vtable. This file is the contract between the DVB frontend wrapper and the underlying USB transport driver. Study note: command values here are effectively binary protocol definitions, so changes are compatibility-sensitive even though they look like ordinary macros.
