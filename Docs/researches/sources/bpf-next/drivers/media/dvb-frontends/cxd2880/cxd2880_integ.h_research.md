# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_integ.h

Source group: `group-002109-586360a2d23a`
Grouped report: `Docs/researches/groups/group-002109-586360a2d23a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/cxd2880_integ.h`
Header for the integration layer. It exposes init/cancel/check APIs and timing constants such as `CXD2880_TNRDMD_WAIT_INIT_TIMEOUT`, `...WAIT_INIT_INTVL`, and `...WAIT_AGC_STABLE`. Dependencies are limited to `cxd2880_tnrdmd.h`. Study note: these constants govern user-visible tune/init responsiveness, so they are part of the driver’s operational policy rather than mere implementation detail.
