# Research: sources/bpf-next/drivers/media/dvb-frontends/mxl5xx.h

Source group: `group-002119-92436004e0fa`
Grouped report: `Docs/researches/groups/group-002119-92436004e0fa_research.md`

## `sources/bpf-next/drivers/media/dvb-frontends/mxl5xx.h`
Public attach/config header for the MxL5xx driver. `struct mxl5xx_cfg` defines chip address/type, crystal/TS clock settings, and two firmware supply paths (`fw`/`fw_len` or callback `fw_read`). Integration is via `mxl5xx_attach()` when `CONFIG_DVB_MXL5XX` is reachable; otherwise the inline stub warns and returns `NULL`. Study note: this header is the only stable board-facing API here, so platform code must provide correct `type`, `clk`, `cap`, and firmware plumbing.
