# Research: sources/bpf-next/drivers/media/dvb-frontends/sp2.h

Source group: `group-002121-a9baa59500c2`
Grouped report: `Docs/researches/groups/group-002121-a9baa59500c2_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/sp2.h`
- Purpose: public interface for SP2 CI support.
- Important symbols/config: `struct sp2_config` supplies owning `dvb_adapter`, opaque `priv`, and device-specific `ci_control`; exports the CA callback entry points.
- Dependencies/integration: consumers instantiate this via platform data on an I2C device and rely on `sp2.c` to register with DVB CA core.
- Risks: header documents `ci_control` only as `void *`, so the real required callback signature is implicit and easy to get wrong.
