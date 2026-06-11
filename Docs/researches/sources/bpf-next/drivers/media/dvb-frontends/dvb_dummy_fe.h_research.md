# Research: sources/bpf-next/drivers/media/dvb-frontends/dvb_dummy_fe.h

Source group: `group-002116-f424c0d2916d`
Grouped report: `Docs/researches/groups/group-002116-f424c0d2916d_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/dvb_dummy_fe.h`
Header for the dummy frontend attach helpers, exposing separate OFDM/QPSK/QAM constructors and Kconfig-gated stubs. Its role is purely integration-facing: board code can compile against it regardless of whether `CONFIG_DVB_DUMMY_FE` is enabled. Study note: capability and delivery-system semantics live in the C file, so this header is intentionally thin.
