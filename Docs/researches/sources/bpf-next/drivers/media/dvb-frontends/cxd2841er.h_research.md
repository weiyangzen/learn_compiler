# Research: sources/bpf-next/drivers/media/dvb-frontends/cxd2841er.h

Source group: `group-002109-586360a2d23a`
Grouped report: `Docs/researches/groups/group-002109-586360a2d23a_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/cxd2841er.h`
Public attach/config header for the older CXD2841ER-family demodulator. `struct cxd2841er_config` carries the I2C address, crystal selection (`enum cxd2841er_xtal`), and a bitmask of board-policy flags such as gate control, TS serial mode, and “no wait lock”. The two attach entry points split satellite (`cxd2841er_attach_s`) from terrestrial/cable (`cxd2841er_attach_t_c`) and are compiled to warning stubs when `CONFIG_DVB_CXD2841ER` is unreachable. Integration role is pure API surface for board drivers; the main risk is flag misuse because the semantics are packed into raw bits with no type safety or validation here.
