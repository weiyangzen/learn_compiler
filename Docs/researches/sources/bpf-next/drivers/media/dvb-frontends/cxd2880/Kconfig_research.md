# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2880/Kconfig

Source group: `group-002109-586360a2d23a`
Grouped report: `Docs/researches/groups/group-002109-586360a2d23a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2880/Kconfig`
Kconfig entry enabling the CXD2880 SPI-based frontend. It exposes `CONFIG_DVB_CXD2880` as a tristate, depends on `DVB_CORE && SPI`, and defaults to module unless media subdrivers are auto-selected. This is the top build-time gate used by the public attach header and Makefile. Risk is low; the main integration point is ensuring SPI is enabled because the driver stack is transport-specific.
